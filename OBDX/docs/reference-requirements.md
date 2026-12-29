# Reference observations and SIT handoff

| Instance key | Proposed SIT name | Type | CPU | RAM (GiB) | Image family from screenshots |
|---|---|---|---:|---:|---|
| db | obdx-sit-db-server | r6g.4xlarge | 16 | 128 | Oracle Linux 8 hardened ARM64 (Marketplace) |
| app | obdx-sit-app-server | r6g.4xlarge | 16 | 128 | Oracle Linux 9 hardened ARM64 (Marketplace) |
| web | obdx-sit-web-server | r6a.xlarge | 4 | 32 | Oracle Linux 9.8 hardened x86_64 (Marketplace; verify image architecture) |

All reference EC2s: no public IP, IMDSv2 required, monitoring disabled, common IAM role. Reference DB and app/web use different shared VPCs; SIT topology is unknown. Reference DB subnet is labeled public in console: no public IP does not prove private routing. Obtain approved subnet routing and reachability for SIT.

## Reference SG service matrix (not production-ready rules)
| Server | Inbound protocols and ports observed | Rule count |
|---|---|---:|
| DB | TCP 22, TCP 1521, all IPv4 ICMP | 15 |
| App | TCP 22, TCP 7201, TCP 9002, TCP 7001-7010, TCP 7003-7010, all IPv4 ICMP | 17 |
| Web | TCP 22, TCP 4443, TCP 7777, all IPv4 ICMP | 12 |

Map each source to an owner-approved logical source group (operations/admin hosts, DBA team, corporate network, peer application/web host). Preserve differing permitted sources for each port, not a blanket port x CIDR Cartesian product. The reference uses broad private ranges; narrow to authorized SIT scope. DB receives Oracle traffic from app host; app receives TCP 7003-7010 from web host. Reference DB/app outbound allow all IPv4; web outbound destination not shown. Review outbound needs instead of assuming allow-all. Do not copy old DEV CIDRs, IPs or SG IDs. Use assigned private IP/CIDR or allowed SG reference depending on actual network; avoid Terraform dependency cycles by separating SG creation and peer rules when required.

## IAM reference
Reference has AmazonEC2RoleforSSM, AmazonSSMFullAccess, AmazonSSMManagedInstanceCore and CloudWatchAgentServerPolicy. Propose SSMManagedInstanceCore and CloudWatchAgentServerPolicy only if required, with approved extra policy list. Do not automatically replicate broad/legacy policies. Decide whether to create or reference an existing role/profile and key pair. Do not generate a private SSH key in Terraform state.

## Missing deployment inputs
- Workload AWS account ID, AWS region, deployment IAM role/profile and allowed permissions.
- Subnet ID per instance, optional expected VPC IDs, whether subnets are shared, available addresses and correct route/NACL/firewall/SSM/VPC endpoint paths; static private IP assignments if required.
- Approved AMI IDs in target region/account, Marketplace product subscriptions/entitlements, architecture verification, instance-type AZ offerings and EC2 quotas.
- EBS root/additional volumes: size, type, IOPS, throughput, device names, encryption/KMS, retention/delete behavior; screenshots do not show storage details.
- Approved per-port inbound and outbound rule matrix and SIT source CIDRs/SG IDs; identity or address for app-to-DB and web-to-app flows.
- Confirm monitoring, termination protection and tags; confirm backup, agent/bootstrap and OS configuration scope (not assumed in this skeleton).
- Approved state bucket location/name, backend IAM access, encryption/KMS policy, locking, and bootstrap-state retention.
