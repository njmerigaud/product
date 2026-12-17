# AWS OpsWorks Stacks

Product package for **AWS OpsWorks Stacks** in the ZeroBias catalog. AWS OpsWorks Stacks was a configuration management service from Amazon Web Services (AWS). It used Chef to set up and manage applications and the servers they ran on.

## Catalog notes

- AWS ended support for it in May 2024. It suggested AWS Systems Manager, which has its own entry, `amazon.aws.systemsmanager`.
- OpsWorks for Chef Automate and OpsWorks for Puppet Enterprise have their own entry, `amazon.aws.opsworkscm`.

## Key capabilities

| Capability | What it does |
|---|---|
| Stacks and layers | Grouped servers by what they did, such as serving an application or a database. |
| Chef recipes | Configured servers and deployed applications with Chef. |
| Scaling | Started and stopped servers by time or by load. |
| User access | Managed each user's permissions per stack. |

## Official resources

| Resource | Link |
|---|---|
| AWS services that have closed | https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html |
| AWS Systems Manager documentation | https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-opsworks` |
| Package code | `amazon.aws.opsworks` |
| Files | `index.yml` (product metadata), `logo.svg` |
