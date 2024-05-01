---
:warning: We are currently attempting to centralise both pipeline and collection configuration files. This process is very similar for both 
centralised and non-centralised collections the only difference is the change in the location of the old-entity.csv. 
See for a list of collections that we are working on.
---

The removal of unwanted entities is a fairly straightforward process. This may sometimes be necessary to correct errors in data provided by LPA's, such as if they provided entities located outside their LPA boundary or extra unnecessary entities. Please note it may be more appropriate to redirect/merge entities rather than deleting the entity.

#### 1, Find the Entity Number
Identify the entity number of the entity you would like to remove. If you don't have this already, it can be found using the entity's reference within the lookup.csv file.

#### 2, Add entity row to the old-entity.csv File
Add a row in the old-entity.csv file with the corresponding entity number, and any related HTTP response error code (this should be 410 if the entity is being retired). It may also be useful to comment the reasoning for it's deletion on the same line. Once this is done, you can push the changes to the correct repository.
