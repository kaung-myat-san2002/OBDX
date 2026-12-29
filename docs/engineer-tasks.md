# Revised engineer assignments

| Engineer | Branch | File ownership |
|---|---|---|
| 1 | feature/ec2-module | modules/ec2_instance/** |
| 2 | feature/network-security | modules/security_group/**, modules/iam_role/**, modules/ec2_stack/data.tf |
| 3 | feature/core-state | modules/ec2_stack/** except data.tf, modules/state_bucket/**, environments/**, bootstrap-state/**, docs/, README.md, .gitignore |

Coordinate the structure migration first. Merge reviewed scaffold change to develop (or otherwise synchronize all feature branches) before parallel implementation. Agree on interfaces; no concurrent edits to shared files without coordination. Engineer 3 integrates module calls; Engineer 2 owns network data sources. Start with SIT, reuse the same stack for UAT.
