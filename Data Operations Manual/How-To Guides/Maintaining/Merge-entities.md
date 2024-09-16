
There can be duplicates present in a dataset. This primarily takes place where multiple organisations are providing data against the same object (or entity). We do not automatically detect and remove these, the old\_entity table is used to highlight these duplications and provide them under a single entity number.

1. **Create csv file in root and populate**  
   To merge duplicate entities, we make use of the add-redirections command. For this, you will need to have a csv file with the entities you want to merge (we’ll name it `entity-merge.csv` for this explanation) . Imagine that  a `conservation-area` has duplicate entities, one with the entity number 3032307 and the other with number 3033940\. We want to combine both together as they refer to the same entity. We will essentially be redirecting references of 3032307 to 3033940 

   The csv file would look like this:

```
entity_source, entity_destination
3032307,3033940
```

2. **Run add-redirection script**

	Assuming the collection name is ‘conservation-area’, run the command in a virtual environment like so:

```
digital-land add-redirection ./entity-merge.csv -p ./pipeline/conservation-area
```

3. **Check result**

The command in step 2 should have added an entry in corresponding pipeline `old-entity.csv` file like so:

```
old-entity,status,entity
3032307,301,3033940
```

Once verified, the updated old-entity.csv file should then be pushed and merged.

### Conservation areas
When working with `conservation-area datasets`, special attention needs to be paid to the entities. When there are duplicate entities, these will need to be merged. When validating the endpoint, the endpoint_checker will check for duplicate entities. Should it flag that there are duplicated entities with different entity numbers, we need to merge these entities:
In the corresponding old-entity.csv file, add the old entity number (e.g. 44000689) and the new one (e.g.: 44010134) to the file with a status
```
44000689,301,44010134,,,,
```