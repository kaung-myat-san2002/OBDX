# Work allocation

Agree to the proposed module contracts first; assign one owner per file to minimize conflicts.

| Engineer | Feature branch | File ownership | Deliverable |
|---|---|---|---|
| 1 | feature/ec2-module | modules/ec2_instance/** | Generalized EC2 module with ARM64/x86 compatibility, block device configuration, instance profile/key integration and outputs; module tests |
| 2 | feature/network-security | modules/security_group/**, modules/iam_role/**, data.tf | Existing subnet/VPC lookup, SG module + reviewed port matrix, IAM profile module, validation; no managed VPC/subnet resources |
| 3 | feature/core-state | bootstrap-state/**, root main/variables/outputs/locals/provider/backend/versions files, templates, .gitignore, README | Root composition and state setup, provider constraints/lockfile, example config, tests/CI and deployment guide |

Engineer 2 owns `data.tf`; Engineer 3 owns root `variables.tf`, so Engineer 2 requests input changes through the agreed contract rather than editing it concurrently. Engineer 3 integrates all outputs. Engineers review each other's PRs.

## Gates
1. Initial scaffold in shared repo; agree interfaces and pending inputs. Branch independently.
2. Finish module implementation and mock/offline validation; PRs, no AWS apply. Integrate in a reviewed branch.
3. Obtain SIT account/network and approved inputs; verify shared subnet access, AMI entitlement/architecture, IAM and storage.
4. Bootstrap state bucket then initialize correct workload backend, plan, independently review the expected EC2/SG/IAM/EBS resources and absence of network creation. Authorized coordinated deployment only after approval.
