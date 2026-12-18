# Phase 3 – Network Architecture

**Project:** Meridian AWS DevOps and Platform Engineering Reference Architecture  
**Phase:** 3 of 18  
**Status:** COMPLETED – Meridian reference architecture documentation  
**Version:** 1.0  
**Date:** 2026-12-18  
**Primary source:** *Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*, Section 4, pages 19–26  
**Dependencies:** Phase 0 – Project Planning and Requirements; Phase 1 – AWS Account Architecture and Governance; Phase 2 – IAM and Security Foundation  
**Next phase:** Phase 4 – Terraform Foundation

> **Scope statement:** This chapter documents the network architecture and implementation patterns. It does not create AWS resources, approve real-company CIDRs, establish compliance, or authorize production deployment. Terraform and CLI examples are illustrative and must be reviewed against the selected AWS provider/module versions, account IDs, Region availability, quotas, routing design and security approvals.

---

## 1. Executive summary

Meridian uses a multi-account, multi-Region AWS network organized around a dedicated `network-hub` account. The hub owns AWS Transit Gateway (TGW), centralized inspection/egress, Route 53 Resolver endpoints and shared DNS responsibilities. Workload VPCs are isolated by account and Region, use centrally allocated CIDRs, and attach to TGW using dedicated transit subnets.

The primary Region is `us-east-1`; `us-west-2` is the disaster-recovery Region. Production VPCs are designed across three Availability Zones. Production application load balancers remain internal: public requests enter through Route 53, CloudFront, AWS WAF and Shield Advanced, then reach an internal ALB through a CloudFront VPC origin.

The network design has five governing principles:

1. **No overlapping address space.** AWS IPAM in `network-hub` is the source of truth for VPC allocations, including corporate/VPN ranges and future growth.
2. **Segment by trust and blast radius.** Separate accounts/VPCs and TGW route tables prevent non-production from reaching production by default.
3. **No direct public workload ingress.** Public edge services terminate the internet-facing path; application, database and payment workloads remain private.
4. **Constrain and observe egress.** NAT and AWS service endpoints are used for `prod-apps` and non-production; payment egress is inspected centrally with explicit allowlisting.
5. **Treat routing, identity and security as separate controls.** A route only creates a possible network path. Security groups, Network Firewall, endpoint policies, IAM, application authentication and logging still determine whether access is permitted.

## 2. Learning objectives and expected outcomes

After completing this chapter, the engineer should be able to:

- Explain VPCs, subnets, route tables, IGWs, NAT gateways, endpoints, TGW and hybrid connectivity.
- Read the Meridian CIDR plan and explain why IPAM owns allocations.
- Design a three-AZ subnet layout without overlapping CIDRs.
- Explain public, private, intra/edge and database subnet routing.
- Distinguish gateway endpoints from interface endpoints and identify when NAT is still needed.
- Explain TGW attachment association, propagation, route-table segmentation and inter-Region peering.
- Trace DNS queries between VPCs, AWS and corporate DNS.
- Explain security groups, NACLs, Network Firewall, DNS Firewall, WAF and VPC Flow Logs.
- Validate expected connectivity and prove that prohibited paths are blocked.
- Identify cost, availability, scale and operational trade-offs.

## 3. Prerequisites and dependencies

### 3.1 Prior-phase decisions consumed here

| Prior phase | Network dependency |
|---|---|
| Phase 0 | Meridian workload envelope, primary/DR Regions, service tiers, payment boundary, SLO/RPO/RTO assumptions |
| Phase 1 | AWS Organization, `network-hub`, `shared-services`, `prod-apps`, `prod-payments`, `data-lake`, non-production and sandbox accounts |
| Phase 2 | IAM roles for network administration, Terraform OIDC roles, cross-account trust, KMS/logging access, EKS Pod Identity requirement |

### 3.2 Required access

Network implementation roles should be separated by blast radius. Use federated IAM Identity Center access for human operators and short-lived OIDC roles for automation. Avoid static IAM access keys. Network administrators need only the actions required for VPC, IPAM, TGW, Route 53 Resolver, Network Firewall, RAM and logging operations. Production changes require reviewed plans, change approval and an auditable deployment path.

### 3.3 Decisions not made in this phase

- Real corporate/on-premises CIDRs, acquired-company ranges and final IPAM pool hierarchy.
- Exact VPC allocations for accounts not listed in the blueprint (for example, all squad sandboxes).
- Exact Resolver endpoint IPs, security-group IDs, route propagation matrix and firewall rule contents.
- Exact interface endpoint list by account, Region and service usage.
- Final Network Firewall inspection topology and appliance-mode settings for every traffic path.
- VPN customer-gateway public IPs, BGP ASN, tunnel options and ERP vendor routing details.
- IPv6 adoption, egress-only IPv6 design and IPv6 security policy.
- Production quotas, endpoint costs, data-transfer volumes and approved budget.

These are validation gates, not reasons to replace the Meridian reference design.

---

## 4. Meridian network architecture at a glance

### 4.1 Logical topology

```mermaid
flowchart TB
    Internet((Internet users))
    R53[Route 53 public hosted zone]
    CF[CloudFront + WAF + Shield Advanced]
    VPCO[CloudFront VPC origin]
    ALB[Internal ALB in prod-apps]
    EKS[Application pods / EKS]
    DB[(Private data services)]

    Internet --> R53 --> CF --> VPCO --> ALB --> EKS --> DB

    subgraph Org[AWS Organization]
      subgraph Hub[network-hub account]
        TGW[Regional Transit Gateway]
        FW[Inspection VPC / AWS Network Firewall]
        DNS[Route 53 Resolver endpoints + DNS Firewall]
        IPAM[AWS VPC IPAM]
      end
      subgraph Prod[prod-apps account]
        PAPP[prod-apps VPC]
      end
      subgraph Pay[prod-payments account]
        PPAY[prod-payments VPC + dedicated EKS]
      end
      subgraph NonProd[dev / staging / perf]
        NPVPC[Non-production VPCs]
      end
      subgraph Shared[shared-services account]
        SHARED[ECR / CI runners / Argo hub]
      end
      TGW --- PAPP
      TGW --- PPAY
      TGW --- NPVPC
      TGW --- SHARED
      TGW --- FW
      DNS --- TGW
      IPAM -. allocates CIDRs .-> PAPP
      IPAM -. allocates CIDRs .-> PPAY
      IPAM -. allocates CIDRs .-> NPVPC
    end
```

**Interpretation:** The diagram is a logical view, not a complete route map. The blueprint's `rt-prod`, `rt-nonprod` and `rt-shared` are TGW route tables. The network-hub owns shared routing/inspection/DNS services. Actual packet flow depends on both VPC subnet route tables and TGW route-table associations/propagation.

### 4.2 Accounts and network ownership

| Account | Network responsibility |
|---|---|
| `network-hub` | IPAM, TGW, inspection VPC, Network Firewall, Resolver endpoints, shared DNS and routing |
| `shared-services` | ECR endpoints, CI runners, Argo CD hub cluster, Grafana and platform services; connected to production and non-production routing domains under explicit controls |
| `prod-apps` | Non-payment application services, EKS, internal ALB and data services |
| `prod-payments` | Payment, wallet and refund services, dedicated EKS cluster and data tier; tightly controlled connectivity |
| `data-lake` | Analytics data services; no direct unrestricted access to production databases |
| `dev`, `staging`, `perf` | Non-production environments, separated from production by TGW route tables |
| Squad sandboxes | Isolated, disposable environments; exact CIDRs allocated from reserved pools |

Account separation limits blast radius but does not automatically make a workload compliant or secure. Routes, security groups, IAM, encryption, endpoint policies, firewall rules and evidence must all be reviewed.

---

## 5. VPC fundamentals

A Virtual Private Cloud is a logically isolated network in one AWS Region. A VPC spans the Region's Availability Zones, while each subnet belongs to exactly one AZ. A VPC provides the network boundary in which AWS resources receive private addresses, use route tables, and attach security controls.

Key VPC components:

- **CIDR block:** the VPC's address range.
- **Subnet:** a contiguous slice of VPC address space in one AZ.
- **Route table:** destination-to-target rules used by subnets.
- **Internet Gateway (IGW):** VPC attachment enabling internet-routable traffic when routes and public addresses permit it.
- **NAT Gateway:** outbound IPv4 translation for private-subnet resources; it does not create unsolicited inbound access.
- **VPC endpoint:** private access path to supported AWS services or PrivateLink services.
- **Security group:** stateful, resource/network-interface-level allow rules.
- **Network ACL:** stateless subnet-level allow/deny rules.
- **DHCP options and VPC Resolver:** DNS and network configuration support.

A VPC does not become internet-facing simply because an IGW is attached. A subnet's route table and the resource's addressing/security configuration determine whether it can communicate with the internet.

## 6. CIDR and IP address planning

### 6.1 Blueprint address plan

The following table reproduces the Meridian blueprint's stated ranges. It is the reference plan, not proof that the ranges have been allocated in an actual AWS Organization.

| Network | CIDR | Purpose / note |
|---|---:|---|
| Corporate offices and VPN | `172.16.0.0/12` | Reserved; must never overlap with AWS |
| `network-hub` `us-east-1` | `10.0.0.0/16` | TGW attachments, inspection VPC, Resolver endpoints |
| `shared-services` `us-east-1` | `10.1.0.0/16` | ECR endpoints, runners, Argo hub cluster |
| `dev` | `10.10.0.0/16` | Non-production |
| `staging` | `10.11.0.0/16` | Non-production |
| `perf` | `10.12.0.0/16` | Non-production |
| `prod-apps` `us-east-1` | `10.20.0.0/16` | Primary application Region |
| `prod-apps` `us-west-2` | `10.21.0.0/16` | DR Region |
| `prod-payments` `us-east-1` | `10.30.0.0/16` | Primary payments Region |
| `prod-payments` `us-west-2` | `10.31.0.0/16` | DR payments Region |
| `data-lake` `us-east-1` | `10.40.0.0/16` | Analytics |
| Reserved growth | `10.48.0.0/12` | New Regions, cells and acquisitions |

**CTO control:** The IPAM pool in `network-hub` is the source of truth. Teams must not independently choose VPC CIDRs or manually reserve address space outside the IPAM process.

### 6.2 Why overlap is a serious problem

Overlapping ranges create ambiguous routing. If two VPCs or a VPC and corporate network both use the same prefix, TGW, VPN, Direct Connect, peering, DNS and security controls cannot reliably distinguish the intended destination. This can make connectivity impossible or require fragile NAT workarounds.

Before allocating a range, check:

1. All current AWS VPC CIDRs across every account and Region.
2. Corporate, office, VPN and ERP/vendor networks.
3. Other cloud providers and data centers.
4. Acquisitions, subsidiaries and partner networks.
5. Future Regions, additional cells and DR environments.
6. IPv6 addressing strategy, if adopted.

### 6.3 CIDR sizing

IPv4 CIDR size is expressed as a prefix length. A `/16` contains 65,536 addresses; a `/24` contains 256; a `/19` contains 8,192; a `/22` contains 1,024; and a `/28` contains 16. AWS reserves five IPv4 addresses in every subnet, so usable capacity is lower than the raw total.

Subnet sizing must account for:
- EKS node and pod IP allocation model.
- VPC CNI prefix delegation and warm IP/prefix targets.
- Internal load balancer and endpoint ENIs.
- Aurora, MSK, OpenSearch, ElastiCache and other managed-service ENIs/IP requirements.
- Autoscaling bursts, rolling deployments and blue/green capacity.
- AZ failure and recovery headroom.
- Growth, migration and future services.

Do not calculate pod IP capacity from pod count alone. Validate the selected EKS networking mode, instance types, max ENI/IP limits, prefix delegation support, subnet free-address count and Karpenter scaling behaviour in Phase 5.

### 6.4 IPAM hierarchy

Recommended hierarchy for the Meridian model:

```text
AWS Organization
└── IPAM in network-hub (delegated IPAM administration)
    └── Private scope
        └── Enterprise top-level pool
            ├── us-east-1 regional pool
            │   ├── production pool
            │   ├── non-production pool
            │   ├── shared-services / network pool
            │   └── data pool
            ├── us-west-2 regional pool
            │   ├── production DR pool
            │   └── shared-services / DR pool
            └── reserved growth pool
```

The exact pool nesting and allocation rules are an implementation decision. Use IPAM allocation rules to constrain Region, permitted prefix length, account ownership and environment. Enable organization-wide discovery/monitoring where appropriate and alert on unmanaged or overlapping CIDRs.

### 6.5 VPC and subnet allocation policy

- Allocate VPC CIDRs from IPAM, not hand-entered values.
- Use a consistent subnet naming convention: `subnet-<account>-<region>-<az>-<tier>`.
- Reserve contiguous space for future subnet growth and additional AZs.
- Do not reuse a CIDR from a deleted VPC until routing, DNS, logs, peering and dependent systems are verified clean.
- Keep a network inventory mapping account, Region, VPC, CIDR, AZ, subnet tier, route table, TGW attachment and owner.
- Require architecture review for any exception or additional CIDR association.

---

## 7. Subnet architecture

### 7.1 Meridian production subnet tiers

The blueprint specifies five tiers, repeated across three AZs:

| Tier | Per-AZ CIDR size | Example in `prod-apps` primary | Workloads |
|---|---:|---|---|
| Public | `/24` | `10.20.0.0/24`, `10.20.1.0/24`, `10.20.2.0/24` | NAT Gateways only; no application workloads |
| Edge-private / intra | `/24` | `10.20.3.0/24`, `10.20.4.0/24`, `10.20.5.0/24` | Internal ALBs and VPC endpoints |
| Data | `/22` | `10.20.8.0/22`, `10.20.12.0/22`, `10.20.16.0/22` | Aurora, Valkey, OpenSearch, MSK |
| App / private | `/19` | `10.20.32.0/19`, `10.20.64.0/19`, `10.20.96.0/19` | EKS nodes and pods |
| Transit | `/28` | Exact subnet ranges require allocation inside the VPC | TGW attachment ENIs |

The public and edge subnet examples follow the blueprint. The exact transit subnet CIDRs are not explicitly supplied in the address table; allocate a dedicated `/28` per AZ from the remaining VPC range and record the exact values in IPAM/Terraform.

**Important naming clarification:** The blueprint calls the internal ALB/endpoint tier `intra_subnets` in its Terraform module example and describes it as edge-private. This is not the same as a subnet with no route outside the VPC in every possible implementation. Define route intent explicitly rather than infer behaviour from the Terraform variable name.

### 7.2 Subnet placement

- **Public subnet:** hosts NAT Gateway resources only in the Meridian workload VPC design. A public subnet has a route to an IGW; this does not mean all resources in it are automatically reachable.
- **Edge-private subnet:** hosts internal ALB nodes and interface endpoint ENIs. It must not be given an IGW default route.
- **Application subnet:** hosts EKS worker nodes and pod ENIs/IPs. Private egress is through the same-AZ NAT Gateway and/or approved endpoints.
- **Data subnet:** hosts managed database and messaging/data service network interfaces. Do not provide general internet egress.
- **Transit subnet:** dedicated TGW attachment subnet per AZ. Keep it separate from application and database capacity.

### 7.3 Route table intent by tier

| Subnet tier | Typical routes | Explicitly avoid |
|---|---|---|
| Public/NAT | VPC local; `0.0.0.0/0` → IGW | Application nodes or general-purpose public EC2 |
| Edge-private | VPC local; endpoint routes as applicable; selected TGW routes only if required | Default route to IGW |
| App | VPC local; S3/DynamoDB prefix-list routes to gateway endpoints; `0.0.0.0/0` → same-AZ NAT or controlled TGW egress path | Direct IGW default route |
| Data | VPC local; narrowly scoped required service routes | General internet default route |
| Transit | VPC local; routes required for TGW attachment and inspection design | Treating transit subnet as a workload subnet |

The exact route table matrix must be produced from approved flow requirements. Avoid a single shared route table for all tiers because it obscures blast radius and makes least-privilege routing harder.

### 7.4 Availability Zone design

Repeat production subnet tiers in three AZs. Place one NAT Gateway in each active AZ and direct private-subnet egress to the NAT Gateway in the same AZ. This avoids making all AZs dependent on a single NAT Gateway/AZ. Managed services should use their supported multi-AZ subnet placement requirements.

For TGW VPC attachments, select a dedicated attachment subnet in every AZ that must exchange traffic through TGW. The attachment ENIs are placed in the selected subnets. Ensure the route tables for both attachment subnets and workload subnets contain the required forward and return routes.

---

## 8. Route tables, IGW and NAT Gateway

### 8.1 How VPC routing works

Each subnet is associated with exactly one route table, either explicitly or through the VPC main route table. A route has a destination prefix and a target. AWS uses the most specific matching route (longest-prefix match) among applicable routes. The VPC local route allows communication within the VPC CIDR.

Common route targets include:
- `local` – traffic within the VPC.
- `igw-...` – internet gateway.
- `nat-...` – NAT Gateway.
- `tgw-...` – Transit Gateway.
- `vpce-...` – gateway endpoint route target (AWS-managed prefix-list route).
- `eni-...` – network interface, where supported by the design.
- `pcx-...` – VPC peering connection.

### 8.2 Internet Gateway

The IGW is attached to a VPC. A subnet is conventionally called public when its route table contains a default route to the IGW. For an IPv4 instance to communicate directly with the internet, it also needs a public IPv4 address or Elastic IP and permissive security controls. The Meridian workload VPC uses the IGW primarily as the public-side egress path for NAT Gateways.

Do not attach public IPs to EKS nodes or application pods as a shortcut for connectivity. Public inbound traffic should terminate at CloudFront/WAF/Shield and reach the application through the private VPC origin path.

### 8.3 NAT Gateway

A public NAT Gateway is deployed in a public subnet, associated with an Elastic IP, and uses the IGW for internet-bound IPv4 traffic. Private subnet route tables point to the NAT Gateway. NAT Gateway permits return traffic for connections initiated from the private subnet; it does not provide unsolicited inbound connectivity.

**Meridian standard:** one NAT Gateway per AZ for `prod-apps` and non-production VPCs where NAT-based egress is required. Each AZ's private route tables use the local AZ NAT Gateway.

Trade-offs:
- Higher hourly and data-processing cost than one shared NAT Gateway.
- Better AZ fault isolation and avoids cross-AZ NAT data charges.
- NAT is not a security firewall or domain allowlist.
- VPC endpoints should be used for supported AWS services to reduce NAT dependency and processing cost.

### 8.4 Route table examples

Illustrative route intent for an application subnet in AZ-A:

| Destination | Target | Purpose |
|---|---|---|
| `10.20.0.0/16` | `local` | VPC-local communication |
| S3 managed prefix list | S3 gateway endpoint | Private service path |
| DynamoDB managed prefix list | DynamoDB gateway endpoint | Private service path |
| `0.0.0.0/0` | NAT Gateway in AZ-A | Approved public IPv4 egress |

Illustrative route intent for a database subnet:
- VPC local route.
- Specific TGW route only if a documented service dependency requires it.
- No default route to IGW or NAT.
- Restrict database ingress with security groups from approved application identities/tiers.

### 8.5 NAT versus centralized egress

Meridian deliberately uses two egress models:

| Workload | Egress | Reason |
|---|---|---|
| `prod-apps` and non-production | NAT Gateway per AZ plus S3, ECR, STS, Secrets Manager, CloudWatch and similar VPC endpoints | Operational simplicity; endpoints keep supported AWS API traffic off NAT |
| `prod-payments` | Central AWS Network Firewall in `network-hub` with explicit domain allowlist for processor, fraud vendor and required AWS endpoints | Enforced, documented egress policy for payment-adjacent systems |

This is a meaningful distinction: a NAT Gateway is an address-translation/egress component; Network Firewall provides traffic inspection and policy enforcement. Do not describe NAT as equivalent to a firewall.

---

## 9. VPC endpoints and PrivateLink

### 9.1 Why endpoints matter

VPC endpoints provide private connectivity to supported AWS services without requiring workloads to traverse a public internet route or NAT Gateway. They also reduce NAT data processing and centralize the service access boundary.

There are two common endpoint families:

**Gateway endpoints**
- Supported for Amazon S3 and DynamoDB.
- Add a service prefix-list route to selected VPC route tables.
- No endpoint ENIs are created.
- No additional endpoint charge.
- Not reachable from on-premises, a peered VPC in another Region or through TGW as though it were local to that VPC. A workload in another VPC needs its own endpoint or an appropriate interface endpoint path.

**Interface endpoints (AWS PrivateLink)**
- Create endpoint network interfaces in selected subnets.
- Use security groups to control traffic to the endpoint ENIs.
- Can provide private access to services such as ECR API/Docker, STS, Secrets Manager, CloudWatch Logs, KMS, EKS Auth and other supported services.
- Charged by endpoint/AZ-hour and data processed; avoid indiscriminate endpoint proliferation.
- Private DNS can make the standard service hostname resolve to the endpoint's private addresses inside the VPC.

### 9.2 Meridian endpoint baseline

The blueprint explicitly calls out endpoints for S3, ECR, STS, Secrets Manager and CloudWatch; endpoint selection must be completed per workload and Region. The following is a practical design inventory, not a claim that every listed endpoint is already deployed:

| Service / function | Likely endpoint type | Why |
|---|---|---|
| S3 | Gateway (and interface only for cross-network use cases) | Artifact, logs and object access without NAT |
| DynamoDB | Gateway | Private VPC access to regional DynamoDB |
| ECR API | Interface | Image metadata/auth API access |
| ECR Docker | Interface | Registry layer pulls |
| STS | Interface | Regional STS API access for private workloads/automation |
| Secrets Manager | Interface | Retrieve secrets without public egress |
| CloudWatch Logs | Interface | Private log delivery/API |
| CloudWatch monitoring | Interface | Metrics/API access where required |
| KMS | Interface | KMS API access from private workloads |
| EKS Auth | Interface | Required by EKS Pod Identity Agent when private cluster nodes lack public EKS Auth access |
| SSM / EC2 Messages / SSMMessages | Interface, if SSM management is selected | Private Systems Manager operations |
| Other service endpoints | Based on dependency | Avoid unneeded recurring endpoint costs |

**Phase 2 integration requirement:** EKS Pod Identity Agent calls the EKS Auth API action `eks-auth:AssumeRoleForPodIdentity`. For private EKS nodes, ensure regional EKS Auth API reachability, normally through the EKS Auth interface endpoint and appropriate endpoint security group rules. Confirm current EKS version/platform and agent deployment model; do not assume the cluster's Kubernetes API endpoint provides EKS Auth API connectivity.

### 9.3 Endpoint security

- Endpoint security group: allow inbound TCP 443 only from approved workload security groups/CIDRs.
- Endpoint policy: restrict principals, actions and resources where service supports it.
- IAM policy: still required; a VPC endpoint policy does not grant IAM permissions.
- Service resource policy: apply where appropriate (for example, S3 bucket policy).
- DNS: enable private DNS only after confirming the intended DNS resolution path.
- Logging: retain relevant CloudTrail data events and service logs where required.
- Resilience: deploy interface endpoint ENIs in multiple AZs for production services where supported.

### 9.4 Endpoint selection method

For each application dependency:
1. Identify service, API hostname and Region.
2. Determine whether gateway endpoint or interface endpoint is supported.
3. Determine whether traffic originates inside the VPC, from on-premises or from another VPC/Region.
4. Check private DNS and resolver interactions.
5. Define endpoint SG, endpoint policy, IAM policy and resource policy.
6. Estimate endpoint-hours and data processing against NAT cost.
7. Test DNS resolution, TLS, IAM authorization and service operation from the workload subnet.

---

## 10. AWS Transit Gateway

### 10.1 Purpose

TGW is the regional network hub that connects VPC attachments and VPN connections. It centralizes routing between accounts and network domains and is shared with workload accounts through AWS Resource Access Manager (RAM).

A TGW attachment does not automatically make every attached VPC mutually reachable. Traffic must be permitted by:
- The source VPC subnet route table.
- TGW attachment subnet selection.
- TGW route-table association and route propagation/static routes.
- The destination VPC route table for the return path.
- Security groups, NACLs and inspection firewalls.

### 10.2 Meridian TGW route-table segmentation

The blueprint defines three route tables:

| TGW route table | Associated networks | Intended reachability |
|---|---|---|
| `rt-prod` | `prod-apps`, `prod-payments`, `data-lake`, `shared-services` | Production-connected services and corporate VPN, with explicit controls |
| `rt-nonprod` | `dev`, `staging`, `perf`, `shared-services` | Non-production environments and corporate VPN |
| `rt-shared` | `network-hub` | Shared DNS and inspection services; hub routing domain |

`shared-services` is intentionally attached to both production and non-production route tables because CI runners and the Argo hub need controlled access to clusters in both trust zones. This is a high-value security boundary: restrict shared-services routes, security groups, IAM, service identities and firewall policies so it cannot become an uncontrolled bridge between production and non-production.

**Important routing clarification:** A route-table association determines which TGW route table is used for traffic arriving from an attachment. Propagation determines which attachment CIDRs are learned by a route table. Avoid broad automatic propagation across all route tables. Prefer explicit association/propagation policy and blackhole routes where they make the isolation intent clearer.

### 10.3 Prod-to-payments connectivity

The blueprint allows `prod-apps` to reach `prod-payments` only on explicitly approved service ports, with security-group references and a Network Firewall rule—not open routing.

Implementation controls:
- Define the precise application-to-payment API flow and owner.
- Add only the required TGW/VPC routes.
- Enforce destination port/protocol in security groups and Network Firewall.
- Use application-layer authentication/mTLS where appropriate.
- Deny all other flows and log denies.
- Test that dev/staging/perf cannot reach payment endpoints.
- Confirm whether security-group referencing is supported for the exact attachment/Region/topology and current AWS feature constraints; if not, use narrowly scoped CIDR rules plus firewall enforcement and document the exception.

Network reachability is not authorization to process cardholder data. Phase 2's PCI scope and QSA validation gates remain in force.

### 10.4 Cross-Region TGW peering

A TGW peering attachment connects the `us-east-1` and `us-west-2` TGWs for replication traffic and DR tooling. TGW peering routes are static; do not assume route propagation across the peering attachment. Add explicit routes in both TGW route tables and corresponding VPC route tables. Validate CIDR non-overlap and failover behaviour.

### 10.5 Hybrid connectivity

Initial blueprint design:
- Two AWS Site-to-Site VPN tunnels from the office and ERP vendor terminate on TGW.
- If ERP/warehouse traffic grows, evaluate two 1 Gbps Direct Connect links at separate locations, retaining VPN as backup.
- Do not order Direct Connect on day one; the blueprint recommends observing actual traffic and lead-time needs first.

For VPN:
- Define customer gateway, BGP ASN or static routing, tunnel inside CIDRs and route advertisement.
- Use redundant tunnels and monitor tunnel state, BGP routes and packet loss.
- Advertise only necessary corporate prefixes.
- Ensure on-premises firewall rules and AWS routes are symmetric.
- Test failover by disabling one tunnel in a controlled window.

For Direct Connect:
- Use separate physical locations for resilience.
- Define Direct Connect gateway and TGW association/allowed prefixes.
- Keep VPN as a tested backup path.
- Validate provider lead time, bandwidth, encryption needs and operational ownership.

### 10.6 TGW routing checklist

- [ ] One TGW per Region in the network-hub account.
- [ ] TGW shared to intended accounts through RAM.
- [ ] Dedicated attachment subnet in each participating AZ.
- [ ] Attachments associated with the intended TGW route table.
- [ ] Propagation enabled only to explicitly approved route tables.
- [ ] No non-production route to production CIDRs.
- [ ] Shared-services access scoped to required destinations/ports.
- [ ] Payment route restricted to named services and ports.
- [ ] Cross-Region peering uses static routes and tested return paths.
- [ ] VPN routes are restricted to approved corporate/vendor prefixes.
- [ ] Flow logs and TGW metrics are monitored.

---

## 11. DNS architecture

### 11.1 Public and private DNS

Meridian DNS model:
- Public hosted zone: `meridian.example`, owned in `network-hub`, managed by Terraform and DNSSEC-signed.
- Private hosted zone per environment, for example `prod.internal.meridian.example`, shared with required VPCs through AWS RAM.
- Route 53 Alias records direct public traffic to CloudFront.
- Failover records direct traffic to the DR stack according to the Phase 12 recovery design.
- Kubernetes service discovery uses cluster DNS; NodeLocal DNSCache is recommended because the blueprint expects DNS to be a potential bottleneck around 6,000 requests/second.

The public domain and all sample names are illustrative. Actual domain registration, DNSSEC key custody, registrar delegation and zone ownership require approval.

### 11.2 Route 53 VPC Resolver

The VPC Resolver is available within each VPC and resolves public DNS, VPC-specific names and associated private hosted zones. Resolver endpoints extend DNS resolution between VPCs/AWS and corporate DNS.

- **Inbound Resolver endpoint:** corporate DNS forwards queries for AWS private zones to the inbound endpoint.
- **Outbound Resolver endpoint:** VPC Resolver forwards selected AWS-originated queries to corporate DNS.
- **Forwarding rules:** map domain suffixes to corporate DNS resolver IP addresses and can be shared across accounts.
- **Private hosted zones:** associate directly or share through RAM according to the account/VPC design.

Deploy endpoints across multiple AZs and use dedicated security groups that allow DNS over UDP/TCP 53 only from approved resolver sources. Route traffic over TGW/VPN/Direct Connect. Do not forward queries to a VPC CIDR + 2 address from another VPC or on-premises network; use Resolver endpoints.

### 11.3 DNS Firewall

Associate Route 53 Resolver DNS Firewall rule groups with VPCs to block known-bad domains and optionally implement allowlist policies. DNS Firewall filters DNS queries that reach VPC Resolver. It is not an IP firewall and does not inspect arbitrary HTTPS/TLS/SSH traffic.

Operational controls:
- Start with alert/monitoring rules where possible.
- Build domain lists for known malicious destinations and required vendor endpoints.
- Carefully test AWS service domains, ECR, STS, Secrets Manager, EKS Auth, observability, payment processor and fraud vendor names.
- Monitor DNS Firewall query logs and metrics.
- Decide fail-open versus fail-closed by workload tier and threat model. Default fail-closed behaviour favours security but can affect availability if the firewall path is impaired.
- Prevent workloads from bypassing the intended DNS resolver with uncontrolled outbound DNS; use security groups/NACLs and egress controls as appropriate.

### 11.4 Kubernetes DNS

Inside EKS, CoreDNS provides Kubernetes service discovery and forwards non-cluster queries. NodeLocal DNSCache can reduce per-pod DNS load and improve resilience. The Phase 5 cluster chapter will configure the add-on and sizing; this phase defines the VPC-level network dependencies.

Validate:
- CoreDNS can reach upstream VPC Resolver.
- DNS Firewall does not block cluster-required AWS/private zones.
- Resolver endpoint security groups permit required DNS traffic.
- Pod and node security rules permit DNS to CoreDNS/NodeLocal DNSCache.
- DNS latency, NXDOMAIN/SERVFAIL rates, cache hit rate and throttling are observable.

---

## 12. Network security controls

### 12.1 Defense in depth

| Control | Layer | Primary role |
|---|---|---|
| AWS Organizations SCPs / IAM | Account/API control plane | Limit who can change networking and which Regions/actions are allowed |
| Security groups | ENI/resource | Stateful allow rules; primary workload access control |
| Network ACLs | Subnet | Stateless coarse-grained guardrails or explicit deny controls |
| AWS Network Firewall | Network inspection | Stateful/stateless traffic inspection and centralized egress policy |
| Route 53 Resolver DNS Firewall | DNS | Domain-based DNS query filtering |
| AWS WAF | HTTP request | Web request filtering at CloudFront/ALB integration points |
| AWS Shield Advanced | DDoS protection | DDoS detection/response support for protected resources |
| VPC Flow Logs | Telemetry | Record IP traffic metadata for analysis |
| CloudTrail | API audit | Record control-plane changes to VPC/TGW/security resources |

### 12.2 Security groups

Security groups are stateful and allow-only. Return traffic for an allowed connection is automatically permitted. Use them as the primary network access control.

Recommended pattern:
- `sg-edge-alb`: inbound TLS 443 only from the CloudFront VPC origin path / approved source mechanism; outbound only to application target ports.
- `sg-app-pods`: inbound only from approved ALB/security-group sources on application ports; outbound only to required data/service dependencies.
- `sg-database`: inbound database port only from approved application security groups; no broad VPC CIDR ingress.
- `sg-endpoints`: inbound TCP 443 from workload security groups.
- `sg-resolver`: DNS endpoint access only from approved network ranges and resolver clients.
- `sg-network-firewall` / appliance controls: scoped according to AWS Network Firewall deployment requirements.

Use security-group references where supported and validated. Keep rules named, owned, reviewed and tied to application flows. Avoid broad `0.0.0.0/0` egress on sensitive workloads unless a documented egress architecture requires it.

### 12.3 Network ACLs

NACLs are stateless, apply at subnet boundaries and support allow and deny rules. Return traffic must be explicitly allowed, including ephemeral ports. They can be useful for subnet-level guardrails but become difficult to maintain when used as the primary application policy.

For TGW attachment subnets, AWS best-practice guidance commonly uses a consistent NACL that permits the required attachment traffic; do not apply an overly restrictive NACL that breaks return paths. Security groups and Network Firewall should enforce the detailed workload policy.

### 12.4 AWS Network Firewall

The network-hub inspection VPC hosts AWS Network Firewall for centralized payment egress inspection. Firewall policies combine stateless and stateful rule groups. A domain allowlist can be implemented using supported domain-list inspection mechanisms, including TLS SNI and (when TLS inspection is configured and applicable) HTTP host matching.

Key implementation points:
- Build explicit allowlists for payment processor, fraud vendor and required AWS endpoints.
- Decide whether TLS inspection is required; it introduces certificate, privacy, compatibility and operational considerations.
- Route both forward and return traffic through the intended inspection path.
- For TGW centralized inspection, validate appliance mode and symmetric routing; stateful inspection can fail if return traffic bypasses the same appliance path.
- Keep firewall subnet route tables, TGW route tables and VPC route tables consistent.
- Log allowed and blocked flows and route logs to central security/log archive storage.
- Roll out rules in alert/monitor mode where supported before enforcement; test critical checkout/payment flows.
- Document emergency change and rollback procedures.

### 12.5 Payment network isolation

`prod-payments` is a dedicated account and EKS cluster. Minimum network posture:
- Private workload and data subnets; no public IPs on nodes or pods.
- Centralized, explicitly allowlisted egress through Network Firewall.
- Only the exact application-to-payment service path from `prod-apps` is permitted.
- Restrict inbound payment access to named service identities and ports.
- No broad route from non-production to payment networks.
- Separate DNS rules, security groups, logging and change approval.
- Use end-to-end application authentication and encryption.
- Preserve independent evidence and access controls for the payment account.

Dedicated account and network segmentation reduce scope and blast radius but do not by themselves establish PCI DSS compliance. Phase 2's QSA/assessor validation remains mandatory.

### 12.6 Edge security and private origins

Blueprint request path:

```text
Client
  -> Route 53 public alias
  -> CloudFront
       -> AWS WAF + Shield Advanced
       -> CloudFront VPC origin (private path)
  -> Internal ALB (3 AZs, TLS)
  -> AWS Load Balancer Controller / IP targets
  -> Ready application pod
```

There is no public ALB in this design. CloudFront VPC origins support private ALB/NLB/EC2 origins in VPC subnets. Ensure the origin type, Region, subnet and security group prerequisites are satisfied by the current CloudFront feature documentation before implementation.

WAF rollout recommendation from the blueprint: begin new rules in count mode, inspect sampled requests/logs for approximately one week, tune false positives, then enable blocking. This is especially important for checkout and login. WAF managed rules, bot controls and rate limits must be tested against legitimate traffic and abuse patterns.

---

## 13. EKS network dependencies (boundary with Phase 5)

This phase defines network prerequisites; Phase 5 will configure the cluster.

- EKS control-plane endpoint access must be private or deliberately restricted according to the cluster administration model.
- Nodes and pods live in private application subnets.
- Internal ALB and endpoint ENIs use edge-private subnets.
- The AWS Load Balancer Controller needs access to required AWS APIs through NAT or VPC endpoints.
- ECR image pulls require ECR API and Docker endpoints plus S3 access for image layers (validate current endpoint requirements).
- EKS Pod Identity Agent requires EKS Auth API access; for private subnets create the EKS Auth interface endpoint and permit the agent's traffic.
- Cluster DNS and NodeLocal DNSCache need reliable access to VPC Resolver.
- Security groups must permit required control-plane, node, pod, ALB, DNS and endpoint traffic.
- Subnet IP headroom must support Karpenter scale-out and rolling deployment surge.
- Avoid assuming that EKS cluster endpoint access and AWS service API endpoint access are the same network path.

---

## 14. High availability and disaster recovery

### 14.1 Multi-AZ

- Three AZs in `us-east-1` for production VPCs.
- Repeat subnet tiers in each AZ.
- One NAT Gateway per AZ for NAT-based egress.
- Interface endpoints deployed across multiple AZs where production availability requires it.
- TGW attachments have subnet presence in every participating AZ.
- Resolver endpoints span multiple AZs.
- Avoid single-AZ firewall, DNS, VPN or NAT dependencies.

### 14.2 Multi-Region

- `us-east-1` is primary; `us-west-2` is DR.
- Separate non-overlapping CIDRs for primary and DR.
- TGW peering connects Regions for replication and DR tooling.
- Private hosted zones, Resolver rules, endpoints and firewall policies must be replicated/recreated per Region as appropriate.
- Route 53 failover records direct traffic to the DR edge according to Phase 12.
- Do not assume TGW peering alone provides application failover; compute, data replication, certificates, DNS, secrets, quotas and operational runbooks are separate dependencies.

### 14.3 Recovery tests

Test at least:
- Loss of one AZ and same-AZ NAT failure.
- Loss of a TGW attachment or route propagation error.
- Network Firewall failover and symmetric return routing.
- Resolver endpoint impairment and DNS Firewall fail-open/closed behaviour.
- VPN tunnel loss and recovery.
- Region-level DR DNS failover.
- Endpoint service/DNS failure.
- Route rollback after an erroneous Terraform apply.

The formal RTO/RPO targets are owned by Phase 0 and will be implemented and tested in Phase 12.

---

## 15. Monitoring, logging and operations

### 15.1 Required telemetry

- VPC Flow Logs for all relevant workload VPCs, delivered to the central `log-archive` account.
- TGW Flow Logs where supported/required by the design.
- AWS Network Firewall alert/flow logs.
- Route 53 Resolver query logs and DNS Firewall logs/metrics.
- CloudTrail organization trail for VPC/TGW/IPAM/Resolver/Firewall control-plane changes.
- NAT Gateway bytes, packets, connection and error metrics.
- TGW bytes, packet drops and attachment health.
- VPN tunnel state, BGP status, packet loss and throughput.
- Endpoint ENI health and service reachability tests.
- IPAM utilization and subnet free-address alarms.
- DNS latency, timeout, NXDOMAIN and SERVFAIL signals.

VPC Flow Logs are metadata about IP traffic, not packet captures. They are useful for diagnosing rejected traffic, unexpected paths and traffic patterns but do not show application payloads.

### 15.2 Operational ownership

| Activity | Primary owner | Supporting team |
|---|---|---|
| IPAM pools and address allocation | Network platform | Cloud governance |
| TGW and route tables | Network platform | Security engineering |
| Network Firewall policies | Security engineering | Network platform, payments |
| VPC/subnet and workload security groups | Platform/service owner | Security engineering |
| Resolver, private zones and DNS Firewall | Network platform | Platform/SRE |
| VPC Flow Logs and retention | Security/logging platform | Network platform |
| VPN/Direct Connect | Network platform | Corporate IT / vendor |
| Payment network exceptions | Security + payments owner | Legal/compliance as applicable |

### 15.3 Change management

- All route, CIDR, SG, NACL, endpoint, Resolver and firewall changes go through version control and peer review.
- Use small Terraform states/stacks by blast radius (Phase 4).
- Export or snapshot current route/SG/firewall policy before high-risk changes.
- Apply non-production first, then production with explicit approval.
- Validate both forward and return routes.
- Keep a rollback commit and a tested emergency console procedure.
- Alert on console drift and unmanaged network resources.

---

## 16. Cost considerations

Major network cost drivers:
- NAT Gateway hourly charges and per-GB processing.
- Cross-AZ traffic when workloads use NAT/inspection in another AZ.
- Interface endpoint hourly charges per AZ and per-GB processing.
- TGW attachment-hours and per-GB data processing.
- Network Firewall endpoint-hours and traffic processing.
- VPN connection charges; Direct Connect port/provider charges.
- Resolver endpoint-hours and query volume.
- Flow log ingestion, storage, retention and analytics.
- CloudFront, WAF and Shield costs at the edge.

Optimization controls:
- Use S3/DynamoDB gateway endpoints where suitable.
- Add interface endpoints for high-volume AWS APIs when the cost is lower than NAT and the private path is operationally valuable.
- Keep NAT per AZ for resilience; do not consolidate blindly to save cost.
- Avoid routing intra-Region traffic across TGW when same-VPC/private service connectivity is appropriate.
- Minimize unnecessary cross-AZ traffic.
- Right-size endpoint deployment based on availability requirements and service usage.
- Use lifecycle/retention policies for flow and firewall logs.
- Track network costs by account, Region, environment and service owner.

No approved Meridian network cost is asserted in this chapter. The Phase 0 cloud budget is a planning estimate and must be validated against actual traffic and pricing.

---

## 17. AWS Console implementation guide

This is a navigation and configuration checklist. Do not execute in a live account without approved change controls.

### 17.1 VPC IPAM

1. Open **VPC Console → IPAM** in the designated IPAM home Region.
2. Create/verify IPAM and organization integration/delegated administration.
3. Create private scope and top-level pool.
4. Provision regional pools for `us-east-1` and `us-west-2`.
5. Create child pools for production, non-production, shared/network and data use cases.
6. Configure allocation rules and permitted prefix lengths.
7. Review discovered VPC CIDRs and overlap warnings.
8. Allocate VPC ranges from IPAM; do not type an unapproved CIDR manually.

### 17.2 VPC and subnets

1. **VPC Console → Your VPCs → Create VPC**.
2. Select IPv4 CIDR allocation from the correct IPAM pool.
3. Enable DNS resolution and DNS hostnames.
4. Create three-AZ subnet tiers with tags identifying account, environment, AZ, tier and owner.
5. Create dedicated TGW attachment subnets.
6. Associate explicit route tables with each subnet tier.
7. Review the VPC Resource Map for unexpected IGW/NAT/endpoint routes.

### 17.3 IGW and NAT

1. **VPC Console → Internet gateways → Create internet gateway**.
2. Attach IGW to the intended VPC.
3. Create NAT Gateway in each public subnet and allocate an Elastic IP.
4. Add `0.0.0.0/0 → IGW` only to the public route table.
5. Add `0.0.0.0/0 → same-AZ NAT Gateway` to the appropriate private application route tables.
6. Confirm data subnets have no general internet default route.

### 17.4 VPC endpoints

1. **VPC Console → Endpoints → Create endpoint**.
2. Select service name and endpoint type.
3. For gateway endpoints, select S3/DynamoDB and the correct route tables.
4. For interface endpoints, select VPC, subnets in required AZs, endpoint security group and private DNS option.
5. Attach restrictive endpoint policy where supported.
6. Validate DNS, TLS and IAM permissions from a private workload.

### 17.5 Transit Gateway

1. **VPC Console → Transit Gateways → Create transit gateway** in `network-hub`.
2. Set route-table association/propagation defaults deliberately; avoid accidental full-mesh propagation.
3. Share TGW with intended accounts using **Resource Access Manager**.
4. Create VPC attachments using dedicated transit subnets in each AZ.
5. Create `rt-prod`, `rt-nonprod` and `rt-shared`.
6. Associate and propagate attachments according to the approved matrix.
7. Add static routes for inter-Region TGW peering and required VPN/inspection paths.
8. Review VPC subnet route tables for forward and return routes.

### 17.6 Route 53 Resolver and DNS Firewall

1. **Route 53 → Resolver → Inbound endpoints / Outbound endpoints**.
2. Create endpoints in multiple AZs in the network-hub VPC.
3. Attach security groups permitting TCP/UDP 53 only from approved sources.
4. Create forwarding rules for corporate/private domains and share with VPCs using RAM.
5. Create/associate DNS Firewall rule groups with workload VPCs.
6. Review query logs and failure mode (fail-open/fail-closed).
7. Validate resolution in both directions between AWS and corporate DNS.

### 17.7 Network Firewall and Flow Logs

1. **VPC Console → Network Firewall**; create firewall, policy and rule groups in the inspection VPC.
2. Create dedicated firewall subnets in required AZs.
3. Configure TGW and VPC route tables so inspected flows traverse the firewall symmetrically.
4. Enable appliance mode on TGW attachment where required by centralized inspection design.
5. Enable alert/flow logging and route logs to central storage.
6. **VPC Console → Your VPCs → select VPC → Flow Logs → Create flow log**.
7. Select all traffic (or an explicitly justified filter), S3 destination in log archive, and approved log format.

---

## 18. AWS CLI validation and reference commands

Commands below are read/validation oriented unless stated. Replace placeholders. Run with the correct account and Region context.

### 18.1 Identity and Region check

```bash
aws sts get-caller-identity
aws configure get region
```

Confirm the assumed role and target account before every network operation.

### 18.2 VPC and subnet inventory

```bash
aws ec2 describe-vpcs \
  --region us-east-1 \
  --query 'Vpcs[].{VpcId:VpcId,Cidr:CidrBlock,State:State,IsDefault:IsDefault}'

aws ec2 describe-subnets \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-REPLACE_ME \
  --query 'Subnets[].{SubnetId:SubnetId,Cidr:CidrBlock,AZ:AvailabilityZone,AvailableIPs:AvailableIpAddressCount,PublicIP:MapPublicIpOnLaunch}'
```

Use `AvailableIpAddressCount` as an operational signal; do not rely on it alone for EKS pod capacity.

### 18.3 Route table inspection

```bash
aws ec2 describe-route-tables \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-REPLACE_ME
```

Check:
- Public route table has IGW default route.
- Application subnet route table uses the intended same-AZ NAT or TGW egress route.
- Data subnet route table does not expose general internet egress.
- Gateway endpoint prefix-list routes are present where expected.
- Return routes exist for TGW-connected networks.

### 18.4 IPAM inventory

```bash
aws ec2 describe-ipams --region us-east-1
aws ec2 describe-ipam-pools --region us-east-1
aws ec2 get-ipam-pool-allocations \
  --ipam-pool-id ipam-pool-REPLACE_ME \
  --region us-east-1
```

Confirm pool ownership, allocation status and that VPC CIDRs match the approved inventory.

### 18.5 Transit Gateway inspection

```bash
aws ec2 describe-transit-gateways --region us-east-1
aws ec2 describe-transit-gateway-attachments --region us-east-1 \
  --filters Name=transit-gateway-id,Values=tgw-REPLACE_ME
aws ec2 describe-transit-gateway-route-tables --region us-east-1 \
  --filters Name=transit-gateway-id,Values=tgw-REPLACE_ME
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-REPLACE_ME \
  --filters Name=state,Values=active \
  --region us-east-1
```

Inspect associations and propagation separately; a route present in one TGW table does not imply it is present in all route tables.

### 18.6 Endpoint inspection

```bash
aws ec2 describe-vpc-endpoints \
  --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-REPLACE_ME
```

Verify endpoint state, service name, subnet IDs, private DNS, route-table associations and endpoint policy.

### 18.7 Resolver and firewall inventory

```bash
aws route53resolver list-resolver-endpoints --region us-east-1
aws route53resolver list-resolver-rules --region us-east-1
aws route53resolver list-firewall-rule-groups --region us-east-1
aws network-firewall list-firewalls --region us-east-1
```

### 18.8 Flow log inspection

```bash
aws ec2 describe-flow-logs \
  --region us-east-1 \
  --filter Name=resource-id,Values=vpc-REPLACE_ME
```

Confirm `ACTIVE` status and correct central destination. Use Athena/CloudWatch Logs/SIEM workflows to query records; flow logs are not packet captures.

---

## 19. Terraform implementation patterns

### 19.1 Repository layout (network scope)

Phase 4 will define the full Terraform/Terragrunt standard. For this phase, use separate stacks by ownership and blast radius:

```text
infra-live/
  global/
    ipam/
  us-east-1/
    network-hub/
      tgw/
      inspection-vpc/
      resolver/
      dns-firewall/
    shared-services/
      vpc/
      endpoints/
    prod-apps/
      vpc/
      endpoints/
    prod-payments/
      vpc/
      endpoints/
    dev/
    staging/
    perf/
  us-west-2/
    network-hub/
    prod-apps/
    prod-payments/
  modules/
    vpc/
    tgw-attachment/
    vpc-endpoints/
    resolver/
    network-firewall/
```

A shared module repository should be versioned and reviewed separately. Do not put every VPC, TGW, firewall and endpoint into one state file.

### 19.2 Provider and account boundary

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # Pin the exact provider version in the root module and lock file.
    }
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = "meridian"
      Environment = var.environment
      ManagedBy   = "terraform"
      Owner       = var.owner
    }
  }
}
```

The version constraint is a baseline example, not a substitute for the repository's tested version policy. Phase 4 will standardize provider pinning, lock files, remote state and OIDC execution.

### 19.3 VPC module pattern based on the blueprint

The blueprint uses `terraform-aws-modules/vpc/aws` version `~> 5.16`, IPAM allocation, three AZs, five subnet tiers, one NAT Gateway per AZ and S3 Flow Logs. This pattern is shown to preserve the source architecture; validate the module's current inputs and outputs before use.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.16"

  name = "prod-apps-use1"

  use_ipam_pool      = true
  ipv4_ipam_pool_id  = data.aws_vpc_ipam_pool.prod.id
  ipv4_netmask_length = 16

  azs = ["us-east-1a", "us-east-1b", "us-east-1c"]

  public_subnets = [
    "10.20.0.0/24",
    "10.20.1.0/24",
    "10.20.2.0/24",
  ]

  intra_subnets = [
    "10.20.3.0/24",
    "10.20.4.0/24",
    "10.20.5.0/24",
  ]

  private_subnets = [
    "10.20.32.0/19",
    "10.20.64.0/19",
    "10.20.96.0/19",
  ]

  database_subnets = [
    "10.20.8.0/22",
    "10.20.12.0/22",
    "10.20.16.0/22",
  ]

  enable_nat_gateway     = true
  one_nat_gateway_per_az = true

  enable_dns_hostnames = true
  enable_dns_support   = true

  enable_flow_log             = true
  flow_log_destination_type   = "s3"
  flow_log_destination_arn    = var.central_flow_log_bucket_arn

  private_subnet_tags = {
    "karpenter.sh/discovery"        = "prod-use1"
    "kubernetes.io/role/internal-elb" = "1"
  }
}
```

**Implementation cautions:**
- The sample subnet CIDRs are blueprint examples for `prod-apps us-east-1`; do not reuse them in another VPC.
- The module's `private_subnets`, `intra_subnets` and `database_subnets` have module-specific routing semantics. Review the module documentation and generated route tables.
- The blueprint does not provide exact transit subnet ranges; create them explicitly in a separately reviewed subnet map.
- Ensure the IPAM pool and VPC CIDR allocation mechanism are compatible with the module version.
- Ensure the Flow Logs destination bucket policy, encryption, ownership and cross-account delivery are configured in the log-archive account.
- Use Terraform outputs to publish VPC, subnet, route-table and attachment identifiers to dependent stacks.

### 19.4 IPAM allocation example (conceptual)

```hcl
data "aws_vpc_ipam_pool" "prod" {
  filter {
    name   = "description"
    values = ["meridian-us-east-1-production"]
  }
}

# The VPC module consumes the selected IPAM pool and requests a /16.
# Do not hard-code a second CIDR source that bypasses IPAM governance.
```

The exact data-source filters depend on the IPAM pool metadata strategy. Prefer stable IDs passed from a controlled environment configuration over ambiguous description matching.

### 19.5 TGW route-table design example

```hcl
resource "aws_ec2_transit_gateway_route_table" "prod" {
  transit_gateway_id = var.transit_gateway_id
  tags = {
    Name = "rt-prod"
  }
}

resource "aws_ec2_transit_gateway_route_table" "nonprod" {
  transit_gateway_id = var.transit_gateway_id
  tags = {
    Name = "rt-nonprod"
  }
}

resource "aws_ec2_transit_gateway_route_table" "shared" {
  transit_gateway_id = var.transit_gateway_id
  tags = {
    Name = "rt-shared"
  }
}
```

Associations and propagations should be defined explicitly in the account/attachment stack. The intended matrix is more important than the resource count: do not enable default propagation to all tables and then try to patch isolation with ad hoc routes.

### 19.6 Gateway endpoint example

```hcl
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = var.vpc_id
  service_name      = "com.amazonaws.${var.aws_region}.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = var.application_route_table_ids

  policy = data.aws_iam_policy_document.s3_endpoint.json

  tags = {
    Name = "meridian-s3-gateway"
  }
}
```

Interface endpoints use `vpc_endpoint_type = "Interface"`, subnet IDs, security-group IDs and private DNS configuration. Exact service names and endpoint policy contents must be validated per Region/service.

### 19.7 Security-group policy pattern

```hcl
resource "aws_security_group" "database" {
  name        = "prod-database"
  description = "Only approved application workloads may reach the database"
  vpc_id      = var.vpc_id

  ingress {
    description     = "Application PostgreSQL"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = var.approved_application_security_group_ids
  }

  egress {
    description = "No general egress; add only documented dependencies"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = []
  }
}
```

This is a policy illustration, not a complete deployable SG. Terraform provider schemas and the exact representation of empty egress must be validated. In production, define egress rules explicitly and ensure required AWS service, DNS, replication and management flows are not accidentally blocked.

### 19.8 Terraform workflow

Phase 4 will standardize the workflow. Network stacks should follow:
1. `terraform fmt -check`
2. `terraform init`
3. `terraform validate`
4. static analysis and policy checks
5. `terraform plan` from a short-lived OIDC role
6. peer review of CIDR, route, SG, NACL, endpoint and firewall diffs
7. approved apply
8. post-apply route and connectivity tests
9. drift detection and evidence retention

Network changes can sever the automation path itself. Keep a tested break-glass access procedure and avoid changing the only management route in the same apply that depends on it.

---

## 20. Connectivity and security test plan

### 20.1 Meridian acceptance tests

| Test | Expected result |
|---|---|
| Pod in `dev` → pod IP in `prod-apps` | Blocked |
| `prod-apps` → `prod-payments` | Only explicitly approved payment service ports work |
| `prod-apps` → unrelated payment subnet/port | Blocked |
| Public internet → internal ALB DNS name | Fails; ALB is not publicly reachable |
| Public internet → CloudFront hostname | Works for approved application paths |
| CloudFront request matching malicious/card-testing WAF rule | Blocked and visible in WAF logs |
| Private app subnet → S3 through gateway endpoint | Works without NAT for same-Region endpoint traffic |
| Private app subnet → required ECR/STS/Secrets Manager endpoints | Works through private endpoint path |
| EKS Pod Identity agent → EKS Auth API | Works through approved private connectivity |
| Corporate DNS → AWS private zone | Resolves through Resolver inbound endpoint |
| AWS workload → corporate internal DNS zone | Resolves through outbound endpoint/forwarding rule |
| Known-bad domain lookup | Blocked/alerted by DNS Firewall according to policy |
| VPC Flow Logs | Delivered to log-archive and queryable |
| One AZ NAT Gateway failure | Other AZs retain local NAT egress |
| One VPN tunnel failure | Connectivity continues through redundant tunnel |

### 20.2 Validation sequence

1. Verify VPC CIDRs and subnet free IPs.
2. Verify subnet-to-route-table associations.
3. Inspect route tables for public/private/data intent.
4. Verify NAT Gateway per-AZ placement and route targets.
5. Verify endpoint state, ENIs, private DNS and endpoint policy.
6. Verify TGW attachment state, route-table association and propagation.
7. Test forward and return routing for each approved flow.
8. Verify SG/NACL/firewall decisions.
9. Verify DNS from EC2/EKS test workloads and corporate network.
10. Confirm WAF, Network Firewall, DNS Firewall and Flow Logs evidence.
11. Run negative tests from non-production and unauthorized sources.
12. Store evidence with timestamp, account, Region, source, destination and expected/actual outcome.

---

## 21. Troubleshooting guide

| Symptom | Likely causes | Investigation |
|---|---|---|
| Private subnet cannot reach internet | Missing default route, NAT unavailable, wrong AZ NAT target, SG/NACL egress, DNS failure | Inspect route table, NAT state/metrics, subnet association, SG/NACL and resolver |
| Only one AZ loses egress | NAT Gateway in that AZ or its route is unhealthy | Confirm per-AZ NAT deployment and route targets |
| VPC A cannot reach VPC B | Missing VPC route, TGW attachment missing, wrong association/propagation, no return route, SG/NACL/firewall deny | Inspect both VPC route tables and TGW route tables; check firewall logs |
| Dev can reach production unexpectedly | Over-broad TGW propagation, route leak, broad SG rule, shared-services bridge | Disable unintended propagation/routes, add deny/blackhole where appropriate, tighten SG/firewall |
| Payment API times out | Firewall allowlist missing, asymmetric routing, return route absent, endpoint/DNS failure | Inspect Network Firewall flow logs, TGW appliance mode, both directions and DNS |
| ECR image pull fails in private subnet | Missing ECR API/Docker endpoints, S3 layer path, endpoint SG/DNS or IAM issue | Validate ECR endpoints, S3 gateway endpoint, DNS, IAM and node role |
| Pod Identity cannot obtain credentials | EKS Auth endpoint missing/unreachable, agent issue, trust policy or SDK issue | Verify EKS Auth interface endpoint, TCP 443, agent, role trust and credential chain |
| Private hosted zone does not resolve | VPC association/RAM issue, conflicting namespace, wrong Resolver rule, DNS Firewall block | Check PHZ association, RAM acceptance, Resolver rules and DNS Firewall logs |
| Corporate DNS cannot resolve AWS names | Inbound endpoint or VPN/TGW route/security group missing | Test endpoint IPs, UDP/TCP 53, route and SG |
| AWS cannot resolve corporate names | Outbound endpoint/rule missing, target resolver unreachable | Check Resolver outbound endpoint, forwarding rule association and corporate DNS reachability |
| Unexpected NAT cost spike | AWS APIs going through NAT, cross-AZ egress, high data volume | Review NAT bytes, Flow Logs and endpoint coverage |
| Subnet IP exhaustion | EKS pod ENIs, prefix allocation, rollout surge, undersized subnet | Check available IPs, CNI mode, node types and IPAM headroom |
| Flow Logs absent | Delivery role/bucket policy, unsupported destination config, log status | Inspect flow log state, S3 policy, KMS policy and delivery errors |

### 21.1 Safe recovery principles

- Do not delete a route or TGW attachment until dependent traffic and return paths are understood.
- Prefer a reviewed route replacement over a broad temporary `0.0.0.0/0` route.
- Preserve current firewall policy and logs before emergency edits.
- If an isolation boundary fails, remove the unauthorized route/propagation first, then investigate the policy path.
- For payment connectivity incidents, follow the payment service incident process and preserve evidence.
- After recovery, perform a root-cause review and add a regression test.

---

## 22. Common mistakes to avoid

1. Allocating CIDRs manually outside IPAM.
2. Overlooking corporate/VPN/vendor networks and creating overlapping address space.
3. Using one NAT Gateway for all AZs without accepting the AZ dependency and cross-AZ cost.
4. Putting EKS nodes or databases in public subnets.
5. Assuming an IGW attachment automatically makes all resources public.
6. Giving data subnets a general internet default route.
7. Assuming a TGW attachment creates full-mesh connectivity.
8. Forgetting the return route from destination VPC to TGW.
9. Allowing default TGW route propagation across production and non-production.
10. Treating `shared-services` as a trusted unrestricted bridge.
11. Assuming a gateway endpoint is reachable from another VPC or on-premises through TGW.
12. Creating interface endpoints without endpoint security groups, endpoint policies or cost review.
13. Forgetting EKS Auth API connectivity for Pod Identity in private subnets.
14. Treating DNS Firewall as an HTTP/TLS firewall.
15. Using NACLs as the primary application security control without accounting for stateless return ports.
16. Sending centralized stateful firewall traffic through asymmetric routes.
17. Assuming account isolation alone proves PCI compliance.
18. Treating VPC Flow Logs as packet captures or application logs.
19. Enabling WAF block mode without first checking false positives.
20. Forgetting that DNS, endpoint, route, firewall and IAM policies must agree.

---

## 23. Architecture decisions and validation register

| ID | Decision / issue | Classification | Status / action |
|---|---|---|---|
| NET-ADR-001 | One `/16` VPC per account per Region, centrally allocated | Blueprint | Retain; final pool allocations validated by IPAM |
| NET-ADR-002 | IPAM owned by `network-hub` | Blueprint | Retain; configure organization-wide discovery and allocation policy |
| NET-ADR-003 | Three-AZ production VPC topology | Blueprint | Retain; confirm Region AZ IDs and service availability |
| NET-ADR-004 | Public subnet reserved for NAT Gateways; workloads private | Blueprint | Retain |
| NET-ADR-005 | Five subnet tiers: public, edge-private, app, data, transit | Blueprint + CTO clarification | Retain; exact transit CIDRs to be assigned |
| NET-ADR-006 | NAT Gateway per AZ for app/non-production egress | Blueprint | Retain; cost and AZ route validation required |
| NET-ADR-007 | S3/DynamoDB gateway endpoints and selected interface endpoints | Blueprint + best practice | Retain; endpoint matrix by workload to be approved |
| NET-ADR-008 | TGW in network-hub shared via RAM | Blueprint | Retain |
| NET-ADR-009 | Separate `rt-prod`, `rt-nonprod`, `rt-shared` | Blueprint | Retain; explicit association/propagation matrix required |
| NET-ADR-010 | Shared-services attaches to both prod and non-prod route domains | Blueprint | Retain with strict segmentation and monitored cross-domain access |
| NET-ADR-011 | TGW peering between `us-east-1` and `us-west-2` | Blueprint | Retain; static routes and DR test required |
| NET-ADR-012 | Payment egress inspected centrally with allowlist | Blueprint | Retain; symmetric routing/TLS inspection decision to validate |
| NET-ADR-013 | Prod-apps to payments only on approved service ports | Blueprint | Retain; validate SG reference support and exact flow matrix |
| NET-ADR-014 | Route 53 Resolver endpoints in hub; DNS Firewall in all VPCs | Blueprint | Retain; rule groups and failure mode per workload tier |
| NET-ADR-015 | Public Route 53 zone in hub; private zones per environment | Blueprint | Retain; domain ownership and DNSSEC key management to validate |
| NET-ADR-016 | CloudFront VPC origin to internal ALB; no public ALB | Blueprint | Retain; verify current feature prerequisites before deployment |
| NET-ADR-017 | Two VPN tunnels initially; Direct Connect only when justified | Blueprint | Retain; vendor/corporate routing details required |
| NET-ADR-018 | EKS Pod Identity EKS Auth API private reachability | Phase 2 dependency + CTO requirement | Include EKS Auth interface endpoint where private nodes need it |
| NET-ADR-019 | IPv6 strategy | Missing decision | Defer; no IPv6 CIDR allocation assumed |
| NET-ADR-020 | Exact IPAM pool hierarchy and allocations for all 14 squad sandboxes | Missing decision | Define during real-company adaptation and account vending integration |

### 23.1 Notable blueprint ambiguities

- The blueprint's subnet table defines public, edge-private, app, data and transit tiers, while the sample Terraform module names the edge-private tier `intra_subnets`. Route semantics must be explicitly validated.
- The CIDR plan lists a `/16` for `network-hub`, but the precise subnet plan for its inspection VPC, TGW attachment interfaces and Resolver endpoints is not supplied.
- The blueprint's `rt-shared` says the hub can reach “everything (DNS, inspection)”. This must not be implemented as unrestricted bidirectional reachability; define exact service paths and firewall policy.
- The exact TGW attachment association/propagation matrix and static routes are not provided. This chapter preserves the three route-table model and identifies the required matrix as an implementation artifact.
- The exact list of AWS interface endpoints is not exhaustive in the blueprint. The endpoint inventory here is a proposed baseline; validate service dependencies and cost.
- Security-group referencing for the prod-apps-to-payments path must be checked against current AWS support for the chosen TGW topology.
- The exact Network Firewall deployment pattern, appliance-mode settings and TLS inspection choice are not specified. They require a detailed route-flow design before implementation.

---

## 24. Acceptance criteria

Phase 3 is accepted as a **Meridian reference architecture chapter** when:

- [x] The source blueprint's network design and CIDR plan are captured.
- [x] VPC, subnet, route table, IGW and NAT concepts are explained.
- [x] Three-AZ subnet tiering and IPAM governance are documented.
- [x] VPC endpoint types, purposes and constraints are documented.
- [x] TGW account connectivity, route-table segmentation and cross-Region peering are documented.
- [x] Hybrid VPN and future Direct Connect strategy is documented.
- [x] Route 53 Resolver, private hosted zones and DNS Firewall are documented.
- [x] Security groups, NACLs, Network Firewall, WAF, Shield and Flow Logs are covered.
- [x] Phase 2 EKS Pod Identity EKS Auth API dependency is incorporated.
- [x] Console navigation, CLI validation, Terraform patterns, tests and troubleshooting are included.
- [x] Blueprint ambiguities and real-company validation gates are recorded.
- [x] Master Progress Tracker is updated.
- [ ] AWS resources deployed and validated.

The final unchecked item is intentionally separate from documentation acceptance. No deployment was requested or performed.

## 25. Knowledge-check questions

1. Why does Meridian use IPAM rather than letting each account choose a VPC CIDR?
2. What is the difference between a VPC and a subnet, and why is each subnet tied to one AZ?
3. What makes a subnet public in AWS routing terms?
4. Why does an IGW attachment alone not make every EC2 instance publicly reachable?
5. Why does Meridian deploy one NAT Gateway per AZ?
6. When should a gateway endpoint be preferred over an interface endpoint?
7. Why can an S3 gateway endpoint not simply be used by an on-premises client through TGW?
8. What is the difference between TGW route-table association and route propagation?
9. How do `rt-prod` and `rt-nonprod` enforce segmentation?
10. Why is `shared-services` a sensitive network trust boundary?
11. Why must forward and return routes both be present for TGW connectivity?
12. Why does centralized stateful firewall inspection require symmetric routing?
13. What is the difference between security groups and NACLs?
14. What can Route 53 Resolver DNS Firewall block, and what can it not inspect?
15. Why does EKS Pod Identity need EKS Auth API reachability?
16. What evidence would prove that a public client cannot directly reach the internal ALB?
17. How would you prove that a dev workload cannot reach a production pod IP?
18. Why does a dedicated payments account not automatically prove PCI DSS compliance?

## 26. Practical exercises

### Exercise A – CIDR review

Create an inventory of every AWS VPC and corporate/vendor range. Check the Meridian ranges for overlap. Propose an IPAM hierarchy with production, non-production, shared/network and DR pools. Do not allocate real ranges until the network owner approves the plan.

### Exercise B – Subnet map

For a hypothetical production VPC, create a three-AZ subnet map for public, edge-private, app, data and transit tiers. Calculate raw and usable address capacity. Document expected EKS node/pod, endpoint ENI and managed-service IP consumption.

### Exercise C – Route analysis

Draw route tables for one AZ's public, app and data subnets. Trace:
- App pod to public package repository.
- App pod to S3.
- App pod to Aurora.
- App pod to payment API.
- Internet client to internal ALB.

Identify every route and security control on each path.

### Exercise D – TGW isolation

Build a route association/propagation matrix for `rt-prod`, `rt-nonprod` and `rt-shared`. Show why dev cannot reach prod. Explain how shared-services reaches only approved cluster endpoints without becoming a transit bridge.

### Exercise E – DNS and endpoints

Create a DNS flow diagram for:
- An EKS pod resolving a Kubernetes service.
- A pod resolving an AWS service through a PrivateLink endpoint.
- A corporate client resolving a private Route 53 record.
- An AWS pod resolving an ERP vendor hostname.
- A blocked domain query evaluated by DNS Firewall.

### Exercise F – Failure injection plan

Write a safe, non-production test plan for one NAT Gateway failure, one VPN tunnel failure, one TGW route withdrawal and one DNS Firewall policy error. Include expected alarms, user impact, rollback and evidence.

---

## 27. Completion summary and next phase

**Phase 3 – Network Architecture: COMPLETED** as a standalone Meridian reference-design chapter, version 1.0.

The chapter preserves the blueprint's:
- `network-hub` and multi-account VPC model.
- IPAM-managed non-overlapping CIDR plan.
- Three-AZ production subnet architecture.
- NAT-per-AZ and endpoint strategy.
- TGW route-table segmentation and cross-Region peering.
- Centralized payment egress inspection.
- Route 53 Resolver, DNS Firewall and Flow Logs.
- CloudFront/WAF/Shield to private internal ALB request path.
- Initial Site-to-Site VPN and conditional future Direct Connect approach.

**No AWS resources were deployed.** Before production implementation, validate corporate/vendor CIDRs, IPAM pools, subnet allocations, route/propagation matrix, firewall topology and allowlists, Resolver design, endpoint inventory, quotas, Region support, costs and security/compliance approvals.

**Next in the official roadmap:** Phase 4 – Terraform Foundation.
