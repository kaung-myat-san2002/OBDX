# OBDX Terraform - SIT / UAT starter structure

**Status: structure only. Not deployable. Do not run plan, apply or destroy against any AWS account.** All Terraform `.tf` files are TODO stubs, deliberately reserved for the three engineers.

## Scope and priorities
1. SIT first: three EC2 instances using the common sizing baseline.
2. UAT second: same baseline server sizing, independently configured instance count and network.
3. DEV is completed and outside this Terraform rollout; do not touch or import its resources. Migration, Pre-Prod, PROD and DR are deferred. The shared modules must support future sizing and counts.

## Architecture
Each `environments/<env>` is a separate root with its own provider, backend, inputs and state. Each `bootstrap-state/<env>` is a separate state-bucket bootstrap root calling `modules/state_bucket`. Bootstrap state must be secured independently of workload state; never commit it. `modules/ec2_stack` composes the reusable EC2, IAM and security group modules and performs read-only network lookups. Existing VPCs, subnets, route tables, gateways, NACLs and network shares are managed by the project owner, not this code.

## Collaboration
See `docs/engineer-tasks.md` and `docs/module-contracts.md` before implementation. The existing Git repository and branch history must be preserved. Review the structure migration before replacing the old scaffold; do not copy a new .git directory or force-push.

## Deployment policy
Do not use the old DEV identifiers or CIDRs. Fill only approved target account/region, network, image, storage, security and access information. Use independent S3 buckets/keys, native S3 locking, account guards, and least-privilege access. Keep actual tfvars, backend.hcl, credentials, state and plan files out of Git. Commit generated provider lockfiles after initialization. Validate, test and review the exact plan before any authorized apply.
