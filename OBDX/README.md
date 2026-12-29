# OBDX Terraform - SIT starter structure

**Status: scaffold only. Do not run plan, apply, or destroy against any account or existing state.** These files are intentionally TODO stubs for three engineers, not implemented Terraform resources. The new SIT account and network do not exist yet. No DEV identifiers or CIDRs are used. Review the contracts together before coding.

## Scope
- Three EC2 instances (DB, app, web) using a single reusable EC2 module and per-instance inputs.
- Reusable security group and IAM role modules, subject to confirmed ownership and permissions.
- Existing VPC/subnet lookups only; never create or import VPC, subnet, route table, NAT/IGW, NACL or RAM shares.
- One SIT root configuration; no predefined other environment directories. For reuse use different reviewed configuration and independent backend state key/bucket.
- S3 state bootstrap with native locking, versioning, encryption and public access block. Keep bootstrap state separately protected.

## Work allocation
See `docs/engineer-tasks.md`, `docs/module-contracts.md` and `docs/reference-requirements.md`.

## Working rules
1. Agree on module interface names/types before branching. Keep feature branches separate; merge through reviewed PRs.
2. Do not commit actual `terraform.tfvars`, `backend.hcl`, credentials, keys, plans or state. Commit generated `.terraform.lock.hcl` after provider initialization.
3. Offline during development: format, initialize with `-backend=false` when provider access is available, validate, add mock tests. These are not substitutes for a real plan.
4. Before deployment: receive approved account/region, subnet IDs, AMIs, EBS sizing, rules/CIDRs, access and tags; validate account, AZ/architecture, networking/quotas and Marketplace entitlement. Bootstrap and secure the backend; coordinate one authorized apply after plan review. Never reuse an existing environment's state.

Target repository: https://github.com/kaung-myat-san2002/OBDX.git (not pushed from this scaffold).
