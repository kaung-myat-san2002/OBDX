# Reference workload and open requirements

| Server role | Baseline type | Architecture | OS family |
|---|---|---|---|
| DB | r6g.4xlarge | arm64 | Oracle Linux 8 hardened |
| App | r6g.4xlarge | arm64 | Oracle Linux 9 hardened |
| Web | r6a.xlarge | x86_64 | Oracle Linux 9.8 hardened (verify actual image) |

SIT: DB, app, web (three instances). UAT: same baseline sizing, instance count and exact layout pending. DEV completed; reference only. Future Migration/Pre-Prod share the baseline; PROD/DR use independent sizing, not yet in scope. Reference instances have no public IP and require IMDSv2. Reference uses different shared VPCs for DB and app/web; do not assume SIT/UAT replicate that network. Read existing network resources only.

| Role | Reference inbound service ports |
|---|---|
| DB | TCP 22, 1521; IPv4 ICMP |
| App | TCP 22, 7201, 9002, 7001-7010, 7003-7010; IPv4 ICMP |
| Web | TCP 22, 4443, 7777; IPv4 ICMP |

Port/source rules require owner approval per environment; do not apply the whole matrix to every source. Pending: account/region, subnet IDs and VPC mapping, routing/firewall/SSM reachability, AMI IDs/Marketplace eligibility and architecture, EBS size/type/performance/retention/encryption, confirmed CIDRs and peer sources, IAM/key requirements, tags and state backend settings.
