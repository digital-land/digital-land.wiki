
---

:warning: We are currently attempting to centralise both pipeline and collection configuration files. There are
two sets of instructions below depending on whether we have centralised the files for the collection you are 
altering. See for a list of collections that we are working on.
---

## non-centralised instructions

This is needed when adding a dataset that doesn't belong to one of the collections
that already exist.

#### 1. Ensure the collection is noted in the specification

Not doing this won't result in any specific errors but it should be done to ensure that the list of collections in the specification is up to date. This should be done with some visibility from the standards team

#### 2. Use the [collection-template](https://github.com/digital-land/collection-template) to create a repository

The `collection-template` repo is a template repository which can be used to create
new collection repos. This is fairly simple using the Github UI. there is an option
to use the template to create a new repo if you navigate to the `collection-template`
page

#### 3. Update `.README`

Update the details in the readme file.

#### 4. Deactivate actions

The collection comes with the action ready to run every night. This should be paused until
your ready for it to be ran. This can be done by commenting out the following lines in the `.github
/workflows/run_caller.yaml` :

```
schedule:
- cron: 0 0 * * *
```

#### 5. Add endpoints, edit pipeline config files and test locally.

This is where you need to get the pipeline running locally. see our other
processes on this page for how to add data

#### 6. Re-activate actions

Once the collection is ready to be ran nightly uncomment the line from above in
the git workflow yaml file and it will start running nightly!


---
**Process Review**

Everything else is done so it's worth reviewing this process and seeing if there's
anyway we can improve it!

---

## centralised instructions

This is needed when adding a dataset that doesn't belong to one of the collections
that already exist.

#### 1. Ensure the collection is noted in the specification

Not doing this won't result in any specific errors but it should be done to ensure that the list of collections in the specification is up to date. This should be done with some visibility from the standards team

:warning: add in a link to an example specification here and make the collection field clear. Also need to make sure a specification even exists beforehand.

#### 2. Create collection repo 
Create a new collection named after the dataset you wish to add. A template for the collection repository can be found here (https://github.com/digital-land/collection-template). IMPORTANT: The name of the collection must end with "-collection". For example, the "article-4-direction" dataset would need to be called "article-4-direction-collection". Failing to do this will cause issues in the pipeline.

:warning: is the collection-template here up to date? Also, at what point do we test building this collection locally? After step 5?

#### 3. Create Collection and Pipeline folders in [config repo](https://github.com/digital-land/config)

The [config repo](https://github.com/digital-land/config) currently contains collection and pipeline folders for each unique collection held within the pipeline. When adding the collection simply create folders named as they are displayed in the specification

#### 4. Add relevant files

Update the new collection folders by adding in the relevant files which are required of the pipeline ie in the collection folder you would have: endpoint.csv, old-resource.csv and source.csv. And in the pipeline folder you will have the relevant configuration files. These include: column.csv, combine.csv, concat.csv, convert.csv, default-value.csv, default.csv, filter.csv, lookup.csv, old-entity.csv, patch.csv, skip.csv and transform.csv.  

#### 5. Add endpoints, edit pipeline config files and test locally.

This is where you need to get the pipeline running locally. see our other
processes on this page for how to add data

---
**Process Review**

Everything else is done so it's worth reviewing this process and seeing if there's
anyway we can improve it!

---