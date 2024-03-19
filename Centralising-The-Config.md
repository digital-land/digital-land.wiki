
We are in the process of centralising files from all of the collection repos. this is to
support the migration to AWS and also allow us to build up the processes in the config
manager app so that anyone can add an endpoint.

## Progression

See the table below on what has been centralised.

| Collection | Status | Link |
| --- | --- | --- |
| legislation | complete | [here](https://github.com/digital-land/legislation-collection) |
| title boundary | complete | [here](https://github.com/digital-land/title-boundary-collection) |
| national park | complete | [here](https://github.com/digital-land/national-park-collection) |
| ancient woodland | complete | [here](https://github.com/digital-land/ancient-woodland-collection) |
| historic england | complete | [here](https://github.com/digital-land/historic-england-collection) |
| article 4 direction | complete | [here](https://github.com/digital-land/article-4-direction-collection) |
| area of outstanding natural beauty | complete | [here](https://github.com/digital-land/area-of-outstanding-natural-beauty-collection) |
| brownfield land | complete | [here](https://github.com/digital-land/brownfield-land-collection) |
| brownfield site | complete | [here](https://github.com/digital-land/brownfield-site-collection) |
| central activities zone | complete | [here](https://github.com/digital-land/central-activities-zone-collection) |
| conservation area | complete | [here](https://github.com/digital-land/conservation-area-collection) |
| developer contributions | complete | [here](https://github.com/digital-land/developer-contributions-collection) |
| design code | complete | [here](https://github.com/digital-land/design-code-collection) |
| organisation | complete  | [here](https://github.com/digital-land/organisation-collection) |
| document | complete | [here](https://github.com/digital-land/document-collection) |
| flood risk zone | complete  | [here](https://github.com/digital-land/flood-risk-zone-collection) |
| green belt | complete  | [here](https://github.com/digital-land/green-belt-collection) |
| heritage coast | complete  | [here](https://github.com/digital-land/heritage-coast-collection) |
| infrastructure funding statement | complete | [here](https://github.com/digital-land/infrastructure-funding-statement-collection) |
| infrastructure project | complete | [here](https://github.com/digital-land/infrastructure-project-collection) |
| listed building | complete | [here](https://github.com/digital-land/listed-building-collection) |
| local authority district | complete | [here](https://github.com/digital-land/local-authority-district-collection) |
| local nature reserve | complete | [here](https://github.com/digital-land/local-nature-reserve-collection) |
| local planning authority | complete | [here](https://github.com/digital-land/local-planning-authority-collection) |
| local resilience forum boundary | complete | [here](https://github.com/digital-land/local-resilience-forum-boundary-collection) |
| national nature reserve | complete | [here](https://github.com/digital-land/national-nature-reserve-collection) |
| ownership status | complete | [here](https://github.com/digital-land/ownership-status-collection) |
| parish | complete | [here](https://github.com/digital-land/parish-collection) |
| planning permission status | complete | [here](https://github.com/digital-land/planning-permission-status-collection) |
| planning permission type | complete | [here](https://github.com/digital-land/planning-permission-type-collection) |
| ramsar | complete | [here](https://github.com/digital-land/ramsar-collection) |
| region | complete | [here](https://github.com/digital-land/region-collection) |
| site category | complete | [here](https://github.com/digital-land/site-category-collection) |
| site of special scientific interest | complete | [here](https://github.com/digital-land/site-of-special-scientific-interest-collection) |
| special area of conservation | complete | [here](https://github.com/digital-land/special-area-of-conservation-collection) |
| special protection area | complete | [here](https://github.com/digital-land/special-protection-area-collection) |
| tree preservation order | to do | [here](https://github.com/digital-land/tree-preservation-order-collection) |

## Process

The process for centralising a collection's config file is as follows:

* clone config repository if needed (if already cloned then make sure up to date)
* run script X to edit the local files on a branch of config and a branch of the colleciton
* Merge branches in
* Edit the README to state that it has been centralised
* Update list above to show that it has been centralised