Author(s) - Owen Eveleigh

## Introduction
We currently only record data quality issues during the pipeline section of our data workflow. While this is powerful as it can fully explain the transformations being applied to a data point it doesn't provide any framework for more checkpoint style rules which need to be applied to a particular piece of data.

This odp outlines how a new python module focussed on data validations called expectations should be used to apply these checkpoint style checks and we should add two specific checkpoints:

- converted resource - to enable us to run checks on an individual resource to communicate possible errors/warnings back to providers
- Dataset - enables use to run more. internal expectations to see if anything is wrong at the end of dataset creation. 

## Status

 Open 

 * Draft: proposal is still being authored and is not officially open for comment yet
 * Open: proposal is open for comment
 * Closed: proposal is closed for comment with implementation expected
 * On Hold: proposal is on hold due to concerns raised/project changes with implementation not expected

## Detail

### Section 1: Current Data Quality Issues Raised
![our current pipeline setup showing that multiple phases have access to the issue log but not all of them and most of them are row based access to the data](https://github.com/digital-land/digital-land/blob/main/images/current-pipeline.drawio.png)

The above picture shows how through the current pipeline step of our data workflow we regularly record issues to an issues log. At the time of writing this is primarily focussed on only recording issues when either:

- a value is transformed/changed when we beleive we can fix/improve the quality of the data. E.g. We convert the CRS
- a data point/value is removed because we beleive the data is incorrect e.g. a geometry is outside of an appropriate bounding box

However there are requests from the pyublish and the data management teams to record further problems:
- a warning regarding the dat.  but no change needs to be made. For example a field is missing from the data.
- an Error we the current data processing step needs to be stopped. for example a dataset package contains no entities so should not be pushed to s3

I believe that these new types of validations should have a more formal framework to register what checks should be completed against which data at what stage. For example there should be a checkpoint in the above diagram at the converted resource stage (see the above diagram). this would allow us to communicate problems with a resource back to providers if there are elements missing from their data.

Processing issues should still be recorded but only when changes are being made. Together with both processing issues and expectation issues we can easily communicate problems back to publishers. 

The expectation framework can be extended to other places to support any checks the data management team require, even when we don't want to communicate them back to publishers. For example the above diagram shows the dataset step in our data workflow where we create the dataset packages here would be a great place to add another checkpoint where expectations created by the data management team can be ran to either report on possible problems or stop the dataset from being loaded into the platform

### Section 2: Expectations Module

This is where we need to identify or produce a framework for these additional data validationn tests. The word framework here is used as where ever these checks/tests are applied it would be good to have similar meaningful outputs allong with commands to make them runnable in multiple environments.

After looking around we need something very specific. The great expectations python package seemed like if would be useful but after looking at the required set-up and how difficult it is to make custom tests it seemed impractical. Hence work has been done to create our own version with similar ideals but much more customizable. We should regularly review this though as it may reduce the maintainance burden to change in the future.

The main breakdown of the module is that we create checkpoints which take in a set of expected inputs (including data probably through a file path) and run. a set of expectations against that data. The responses to these will be record as expection responses and if problems are found then they. will be raised as expectation issues. 

#### Output Data Models

The above data models show the two output tables from from running expectations. These are initial and we expect them to change but see below for the current reasoning for each field:

Expectation Responses:

* response_id - this should be based on the checkpoint being ran, the data it's being run on and the name of the expectation. Using these three things hopefully over time it could be tracked. It must be unique as it is the key field
* 

#### Issue scopes

We will create different scopes for issues so that depending on the scope of the issue different information will be provided this will massively help when figuring out how to display issues to whoever is interested. Above you can see roughly the set of dataclasses and fields which will need to be made. Over time we'd expect hem to change


### Section 3: Changes to be made and order

The above is difficult to apply at once and will be of different levels of interest to different parties. I suggest the below:

- Code up and test expectations work
- Apply dataset checkpoint
- Apply converted resource checkpoint

#### Apply converted resource checkpoint

Finally we should incorporate tests on the csv that is a converted version of the providers data. This will allow us to run checks and raise problems that can be directly connected to the data provided by them. These checks would be ran in both the pipeline and the publish tool.

As you can see from the above I think it will be worth altering the pipeline for this checkpoint. Right now the mapping phase takes place after the file is converted and read in row-by-row. First of all this checkpoint needs to take place before the streaming begins so that if checks fail with an error than the pipeline is stopped also so that the checkpoint has access to the entire file. To write consistent checks that take into account the changed column names from the mapping phase it would be best to be able to do it before the checks are ran.

Also the mapping phase it repeated for every row right now, given that it will be the same for every row it makes sense to do it in one step. We can then use the column_field mapping to translate between columns and fields whenever we need to refer to their original data.

## Design Comments
