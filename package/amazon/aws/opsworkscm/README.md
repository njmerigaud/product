# AWS OpsWorks for Chef Automate and Puppet Enterprise

Product package for **AWS OpsWorks for Chef Automate and Puppet Enterprise** in the ZeroBias catalog. AWS OpsWorks for Chef Automate and AWS OpsWorks for Puppet Enterprise were services from Amazon Web Services (AWS) that ran managed Chef Automate and Puppet Enterprise servers. This entry covers the API that both used, OpsWorks CM.

## Catalog notes

- AWS ended support for both in May 2024. It suggested Chef SaaS to Chef Automate customers.

## Key capabilities

| Capability | What it does |
|---|---|
| Managed servers | Created and ran Chef Automate and Puppet Enterprise servers. |
| Backups | Backed up servers and restored them. |
| Nodes | Connected the machines that a server configured. |
| Maintenance | Updated servers in a weekly time window. |

## Official resources

| Resource | Link |
|---|---|
| AWS services that have closed | https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-opsworkscm` |
| Package code | `amazon.aws.opsworkscm` |
| Files | `index.yml` (product metadata), `logo.svg` |
