# Amazon Elasticsearch Service

Product package for **Amazon Elasticsearch Service** in the ZeroBias catalog. Amazon Elasticsearch Service is the former name of Amazon OpenSearch Service, a managed search and analytics service from Amazon Web Services (AWS). This entry covers the API from before the new name.

## Catalog notes

- AWS renamed the service on September 8, 2021. The current one has its own entry, `amazon.aws.opensearch`.
- This entry stays because nine AWS security checks in the catalog, ES.1 to ES.9, point to it.

## Key capabilities

| Capability | What it does |
|---|---|
| Domains | Creates and manages search clusters, called domains. |
| Search across domains | Connects domains so that one search covers all of them. |
| Packages | Adds custom dictionaries to a domain. |
| Updates | Installs software updates and new versions. |

## Official resources

| Resource | Link |
|---|---|
| Documentation | https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html |
| What changed with the new name | https://docs.aws.amazon.com/opensearch-service/latest/developerguide/rename.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-es` |
| Package code | `amazon.aws.es` |
| Files | `index.yml` (product metadata), `logo.svg` |
