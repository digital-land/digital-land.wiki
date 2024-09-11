### Pipeline configuration {#pipeline-configuration}

These files control how data is transformed from the resource collected from the endpoint into the fact and entity model described above. Each collection has its own set of configuration files organised into two folders: `collection` and `pipeline`. 

Each `pipeline` configuration file can be used to apply configurations to a particular dataset, endpoint, or resource in the collection by using the dataset name or endpoint/resource hash values in the corresponding fields of the configuration file (each configuration file in pipeline should have a `dataset`, `endpoint` and `resource` field so these are left out of the key fields section below). The `endpoint` and `resource` fields can be left blank to apply a configuration to all resources in a dataset (useful to set default configurations), or just the `resource` field left blank to apply a configuration to all resources from an endpoint.

E.g. this line below in the listed-building column.csv would apply a column re-mapping from `ListEntry` to `reference` for all endpoints and resources in the `listed-building` collection:

```
dataset,endpoint,resource,column,field,start-date,end-date,entry-date
listed-building,,,ListEntry,reference,,,

```

Note: in most cases we prefer configuration to be made against an endpoint rather than a resource, as this means that the configuration persists when an endpoint is updated and a new resource is created.

Note: when configuration changes are applied to a value in a resource they are usually recorded in the issues table (see the Issues and data quality section for more detail).

Each section header here links to the spec for the dataset, and the section gives some information on the key fields used for configuration.

#### collection/endpoint {#collection/endpoint}

Endpoints identify the URLs which are used to collect data from. 

*Endpoint and source section partially copied from: [https://github.com/digital-land/digital-land/wiki/Key-Concepts](https://github.com/digital-land/digital-land/wiki/Key-Concepts)* 

Key fields:

* `attribution` \- statement about the source of the data  
* `collection` \- repeats the name of the thing we are collecting  
* `documentation-url` \- the web link to the providers documentation about the data  
* `endpoint-url` \- the URL of the endpoint itself  
* `endpoint` \- the endpoint hash  
* `entry-date` \- the date the endpoint record was added  
* `end-date` \- the date from which an endpoint is no longer valid  
* `plugin` \- any plugin that is required to successfully collect from an endpoint, e.g. `wfs`, `arcgis`  
* `start-date` \- the date from which an endpoint is valid

`https://github.com/digital-land/digital-land-python/tree/main/digital_land/plugins`

#### collection/source {#collection/source}

Copied from [old ops manual](https://docs.google.com/document/d/1Xm1frOBY-J4mLfigXuFdeq976cQGghhnt0gbmZleAyc/edit#heading=h.n31ol92ltrsr): Sources identify where we get the data from, including providing a documentation-url to the publishers website which can provide additional information on data downloaded from the source. Sources are separate to endpoints but each endpoint should be associated with a source. \-

Key fields:

* `documentation-url` \- the URL of the webpage that links to the endpoint   
* `end-date` \- used to end a source  
* `endpoint` \- the hash for the endpoint associated with the source  
* `licence` \- the licence type provided with the source, one of [these types](https://datasette.planning.data.gov.uk/digital-land/licence)  
* `organisation` \- the organisation providing the source  
* `pipelines` \- the pipelines used to process the source, multiple should be separated by a semi-colon  
* `source` \- the hash for the source

#### collection/old-resource {#collection/old-resource}

This table is used to identify resources which should no longer be processed. When a resource is added here all of the facts it generated will be deleted (though the resource itself will be retained).

Key fields:

* `old-resource` \- the hash of the resource being ended  
* `status` \- the status code for this entry, use `410` for ended *(\!\! are there others which can be used?*)  
* `resource` \- *uncertain, can a resource be re-directed?*  
* `notes` \- to record why this configuration change was made

#### pipeline/column {#pipeline/column}

This table is used to add extra mappings from the resource column headers to our specification field names, for example mapping a field named `UID` in a resource to our `reference` field.

Key fields:

* `column` \- the column header in the resource being mapped  
* `field` \- the field name in our specification the column header should be mapped to

#### pipeline/combine {#pipeline/combine}

Used to combine values across multiple rows. The grouping is based on the reference field so this only works when there are multiple rows per reference (note this happens after concat so concat can be used to create a reference from multiple fields and control the grouping to some extent)

E.g. in the `agricultural-land-classification` collection the `geometry` field of the Natural England is grouped by the reference, resulting in individual polygons being grouped into a multipolygon or geometry collection (is this definitely correct)?

See: [https://github.com/digital-land/config/blob/main/pipeline/agricultural-land-classification/combine.csv\#L2](https://github.com/digital-land/config/blob/main/pipeline/agricultural-land-classification/combine.csv#L2) 

Key fields:

* `field` \- the field that should be grouped  
* `separator` \- a separator to use between the grouped field values, e.g. a hyphen or semicolon to separate strings

*Uncertain about how different field types are combined, need more detail*.

#### pipeline/concat {#pipeline/concat}

Used to combine values across multiple fields into a single one.

E.g. Concatenate the values from `name` and `area_ref` fields to create a unique value for `reference` when there is no unique reference provided in the resource

See: [https://github.com/digital-land/config/blob/main/pipeline/agricultural-land-classification/concat.csv\#L2](https://github.com/digital-land/config/blob/main/pipeline/agricultural-land-classification/concat.csv#L2)

Key fields:

* `field` \- the field to use the concatenated value in  
* `fields` \- a list of the fields in the resource (or our schema?) to concatenate, separated by a semicolon  
* `separator` \- an optional separator to use between the concatenated values

#### pipeline/convert {#pipeline/convert}

*Unsure\!*

#### pipeline/default-value {#pipeline/default-value}

Used to set a default value for all values in a field

E.g. set the value of `flood-risk-level` to 2 for all values from an endpoint in the `flood-risk-zone`, because the data is provided split into a different endpoint per flood risk level but each resource doesn’t record the level explicitly in a field. 

See: [https://github.com/digital-land/config/blob/main/pipeline/flood-risk-zone/default-value.csv\#L3](https://github.com/digital-land/config/blob/main/pipeline/flood-risk-zone/default-value.csv#L3) 

Key fields:

* `field` \- the field to use the default value in  
* `value` \- the value to enter as default in the field

#### pipeline/default {#pipeline/default}

*I think to set a default value using another field in the resource, but uncertain how this is different to column. Need more info.*

#### pipeline/filter {#pipeline/filter}

Used to filter a resource so that only a subset of the records are processed, based on whether the values in one of the resources fields are in a user-defined list.

E.g. to only add records from a resource where the `tree-preservation-zone-type` field has a value of “Area” to the `tree-preservation-zone` dataset.

See: [https://github.com/digital-land/config/blob/main/pipeline/tree-preservation-order/filter.csv\#L6](https://github.com/digital-land/config/blob/main/pipeline/tree-preservation-order/filter.csv#L6)

Key fields:

* `field` \- the field to search for the pattern  
* `pattern` \- the pattern to search for in the field (can just be a string, *does this accept regex like in patch?*)

#### pipeline/lookup {#pipeline/lookup}

Used to map the relationships between the reference that a data provider uses to describe a thing, to the entity number that we have assigned to that thing. It is important to appreciate that there can be a 1:1 or a many:1 relationship here because we may collect data from multiple providers who publish information about the same thing (e.g. both LPAs and Historic England publish conservation area data, so we may map a reference from each to the same entity).

These records are produced at the entity assignment phase when an endpoint is added for the first time. Verifying that the lookups have been produced as expected, and also managing any merging with existing entities is an important stage of the [Adding an endpoint](https://github.com/digital-land/digital-land/wiki/Adding-An-Endpoint) process.

Key fields:

* `prefix` \- the dataset this entity is a part of  
* `resource` \- (not used?)  
* `organisation` \- the organisation who provides data about this entity  
* `reference` \- the identifier used by the provider to refer to this entity  
* `entity` \- the reference we have generated to refer to this entity

#### pipeline/old-entity {#pipeline/old-entity}

Used to redirect and remove entities.

To prevent an entity from appearing on the platform, add a record with status 410 and the entity number to the file and it will be removed.

To redirect an entity, use status 301 along with current entity number and the target entity number. (mainly used for merging geographically duplicated entities)

Key fields:

* old-entity \- current entity number  
* status \- 301 (redirect) / 410 (remove)  
* entity\- target entity number

#### pipeline/patch {#pipeline/patch}

Used to replace values that match a particular string or string pattern with another value.

E.g change any string in the `listed-building-grade` field of a resource in the `listed-building` collection that contains the numeric character “2” to be “II” instead, in order to match the specification.

See: [https://github.com/digital-land/config/blob/main/pipeline/listed-building/patch.csv\#L10](https://github.com/digital-land/config/blob/main/pipeline/listed-building/patch.csv#L10)

* `field` \- the field to search for the pattern  
* `pattern` \- the pattern to search for in the field (*should this be a regex pattern?*)   
* `value` \- the value to use as a replacement for incoming values that match the pattern

#### pipeline/skip {#pipeline/skip}

Sometimes, the raw data contains extraneous lines that can cause issues during processing. To address this, the `skip.csv` file is used to skip specific lines from the raw data.

E.g Consider this endpoint url \- [Endpoint](https://www.worcestershire.gov.uk/sites/default/files/2023-12/2023-12-21_csv_file_1_developer-agreement_202312_education.csv), The file begins with some extra data that we need to skip. 

See: [https://github.com/digital-land/config/blob/main/pipeline/developer-contributions/skip.csv\#L7](https://github.com/digital-land/config/blob/main/pipeline/developer-contributions/skip.csv#L7)

* pattern \- the pattern to search for in the raw endpoint file

#### pipeline/transform {#pipeline/transform}

*Unsure\!*
