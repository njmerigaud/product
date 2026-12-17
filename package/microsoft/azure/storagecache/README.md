# Azure HPC Cache

Product package for **Azure HPC Cache** in the ZeroBias catalog. Azure HPC Cache was a Microsoft Azure service that kept often-used files close to large computing clusters, so that their jobs ran faster. This entry covers its API, Storage Cache.

## Catalog notes

- Microsoft retired it on September 30, 2025.

## Key capabilities

| Capability | What it does |
|---|---|
| File cache | Kept copies of files close to the machines that used them. |
| Storage targets | Connected the cache to Azure Blob Storage and to storage outside Azure. |
| Usage models | Adjusted the cache to the way files were read and written. |

## Official resources

| Resource | Link |
|---|---|
| Retirement notice | https://azure.microsoft.com/en-us/updates?id=hpccacheretirement |
| Documentation | https://learn.microsoft.com/en-us/previous-versions/azure/hpc-cache/hpc-cache-overview |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-microsoft-azure-storagecache` |
| Package code | `microsoft.azure.storagecache` |
| Files | `index.yml` (product metadata), `logo.svg` |
