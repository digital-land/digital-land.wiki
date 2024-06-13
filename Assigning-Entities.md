
---
:warning: We are currently attempting to centralise both pipeline and collection configuration files. There are
two sets of instructions below depending on whether we have centralised the files for the collection you are 
altering. See for a list of collections that we are working on.
---

## Assigning Entities Non-centralised Process

For our service to recognise data from a provider, it must be assigned an entity number in the lookup.csv for the collection.
This happens automatically when running the add-endpoints-and-lookups script, but sometimes you may want to run this process by itself.
For instance, if an endpoint already on the system is updated with a new resource with new entries, these new entries will need to be assigned entity numbers.
The command for this process is as follows:

```
digital-land assign-entities <path-to-resource> <collection-name>
```

For example:
```
digital-land assign-entities collection/resource/1b8ee25a45cf6e874e4822f2e9b0e83c01df18a73d962b4d376dae1288018b4c article-4-direction
```

Note that the resource must have been processed by the pipeline for this process to work. 

---

## Assigning Entities Centralised Process

For our service to recognise data from a provider, it must be assigned an entity number in the lookup.csv for the collection.
This happens automatically when running the add-endpoints-and-lookups script, but sometimes you may want to run this process by itself.
For instance, if an endpoint already on the system is updated with a new resource with new entries, these new entries will need to be assigned entity numbers.
The command for this process is as follows:


:warning: The resource will need to be downloaded before running the below.   

**Downloading resource**

This can be done by downloading the resource directly from the CDN. Look up the correct resource ID using the [endpoint reporting table](https://datasette.planning.data.gov.uk/digital-land/reporting_latest_endpoints), and use it in a URL in this format:

https://files.planning.data.gov.uk/[collection-name]-collection/collection/resource/[resource-id]

For example:  

[https://files.planning.data.gov.uk/tree-preservation-order-collection/collection/resource/ed778c73ea51338d6576fb5992b189f2b94d9f3d5e199f46c1af520d6b0b3e6c](https://files.planning.data.gov.uk/tree-preservation-order-collection/collection/resource/ed778c73ea51338d6576fb5992b189f2b94d9f3d5e199f46c1af520d6b0b3e6c)

You can then save it in your local config repo and use the path in the command below.

**Running command**

```
digital-land assign-entities [PATH_TO_RESOURCE] [ENDPOINT] [COLLECTION-NAME] [DATASET] [ORGANISATION] -c ./collection/[COLLECTION-NAME]/ -p ./pipeline/[COLLECTION-NAME]/
```

For example:
```
digital-land assign-entities collection/tree-preservation-order/resource/4e0de67249898504311f4dde8ebf11bcb1bac52652320505113f4dc85635ea3e  3aeef0b2fb0bb0c85a25bd4491b3c56f70924d6a8ae9d9e22764885965a2b4c7 tree-preservation-order tree-preservation-order local-authority-eng:MDW -c ./collection/tree-preservation-order/ -p ./pipeline/tree-preservation-order/
```

Note that the resource must have been processed by the pipeline for this process to work. 

