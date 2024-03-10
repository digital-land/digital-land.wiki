Author(s) - Owen Eveleigh

## Introduction
We currently only record data quality issues during the pipeline section of our data workflow. While this is powerful as it can fully explain the transformations being applied to a data point it doesn't provide any framework for more checkpoint style rules which need to be applied to a particular piece of data.

This odp outlines how a new python module focussed on data validations called expectations should be used to apply these checkpoint style.

## Status

 Open 

 * Draft: proposal is still being authored and is not officially open for comment yet
 * Open: proposal is open for comment
 * Closed: proposal is closed for comment with implementation expected
 * On Hold: proposal is on hold due to concerns raised/project changes with implementation not expected

## Detail

### Current Data Quality Issues Raised

The above picture shows how through the current pipeline step of our data workflow we regularly record issues to an issues log. At the time of writing this is primarily focussed on only recording issues when either:

- a value is transformed/changed when we beleive we can fix/improve the quality of the data. E.g. We convert the CRS
- a data point/value is removed because we beleive the data is incorrect e.g. a geometry is outside of an appropriate bounding box

However there are requests from the pyublish and the data management teams to record further problems:
- a warning regarding the dat.  but no change needs to be made. For example a field is missing from the data.
- an Error we the current data processing step needs to be stopped. for example a dataset package contains no entities so should not be pushed to s3

I believe that these new types of validations should have a more formal framework to register what checks should be completed against which data at what stage. For example there should be a checkpoint in the above diagram at the converted resource stage (see the above diagram). this would allow us to communicate problems with a resource back to providers if there are elements missing from their data.

Processing issues should still be recorded but only when changes are being made. Together with both processing issues and expectation issues we can easily communicate problems back to publishers. 

The expectation framework can be extended to other places to support any checks the data management team require, even when we don't want to communicate them back to publishers. For example the above diagram shows the dataset step in our data workflow where we create the dataset packages here would be a great place to add another checkpoint where expectations created by the data management team can be ran to either report on possible problems or stop the dataset from being loaded into the platform

### Expectations Module

This is wherre we need to identify or produce a framework for these additional data validationn tests. The word framework here is used as where ever these checks/tests are applied it would be good to have similar meaningful outputs allong with commands to make them runnable in multiple environments.

After looking around we need something very specific. The great expectations python package seemed like if would be useful but after looking at the required set-up and how difficult it is to make custom tests it seemed impractical. Hence work has been done to create our own version with similar ideals but much more customizable. We should regularly review this though as it may reduce the maintainance burden to change in the future.

The main breakdown of the module is that we create checkpoints which take in a set of expected inputs (including data probably through a file path) and run. a set of expectations against that data. The responses to these will be record as expection responses and if problems are found then they. will be raised as expectation issues. 

#### Output Data Models

The above data models show the two output tables from from running expectations. These are initial and we expect them to change but see below for the current reasoning for each field:

Expectation Responses:

* response_id - this should be based on the checkpoint being ran, the data it's being run on and the name of the expectation. Using these three things hopefully over time it could be tracked. It must be unique as it is the key field
* 

#### Issue scopes

We will create different scopes for issues so that depending on the scope of the issue different information will be provided this will massively help when figuring out how to display issues to whoever is interested. Above you can see roughly the set of dataclasses and fields which will need to be made. Over time we'd expect hem to change


### Changes to be made and order

The above is difficult to apply at once and will be of different levels of interest to different parties. I suggest the below:

- Code up and test expectations work
- Apply dataset checkpoint
- Apply converted resource checkpoint

#### Apply converted resource checkpoint

IT it's important that we set up some tests on the csv that is a converted version of the providers data. This will allow us to run checks and raise probllems that can be directly connected to the data provided by them. These checks would be ran in both the pipeline and the publish tool.

As you can see from the above I think it will be worth altering the pipeline for this checkpoint. Right now the mapping phase takes place after the file is converted and read in row-by-row. First of all this checkpoint needs to take place before the streaming begins so that if checks fail with an error than the pipeline is stopped also so that the checkpoint has access to the entire file. To write consistent checks that take into account the changed column names from the mapping phase it would be best to be able to do it before the checks are ran.

Also the mapping phase it repeated for every row right now, given that it will be the same for every row it makes sense to do it in one step. We can then use the column_field mapping to translate between columns and fields whenever we need to refer to their original data.

### Section
Detail of design section. You __might__ want to think about including:

:+1: A picture of the components affected by the design. Extra marks for nicely drawn cartoon pictures.
:+1: A description of how you are going to deploy and test the design.

>If you're about to include any of the following in your design, think again, then once more to be sure:
>
>:-1: Code. You haven't written any code yet :)
>:-1: Pseudocode. If you find yourself writing a complex algorithm then there's a slim chance you might need this. If in doubt, don't.
>:-1: Specification. This is about how it works (design), not about what is is (specification).

#### Sub Section
Sub section of design

* Include Supporting Files, e.g. json/xml/whatever in sub folder
* Include links to relevant repos or external resources
* Include supporting images in sub-folder

### How much detail should I put in?

How much of the system does your change affect? For application changes, familiarise yourself with [Simon Brown's useful 4Cs diagram style](http://static.codingthearchitecture.com/c4.pdf). If the design of this functionality changes the Context diagram you [should] have of the system then provide an updated Context diagram. If the design changes the Containers diagram you have then provide an updated Containers diagram. Any change sufficient in size or complexity to demand an ODP should imply a Component level diagram for the design.

A Class diagram _should_ be unnecessary at this stage unless the design deals specifically with some complex low level details. Bear in mind that supplying a Class diagram before the team have started implementation may prescribe the decisions that should be delegated to the people implementing the change.

A diagram doesn't have to be a perfect keynote-worthy Visio artefact, it just needs to be clear enough and consistent enough to convey the information required. Phone camera and whiteboard & marker or paper & sharpie are usually good, especially if you are capturing a diagram that has changed frequently under discussion.

<img src="images/d-notice-toggle.jpg" alt="Diagram from feature toggle ODP" width="640" height="426">
_An example diagram, by rory80hz_


> Some Useful Tools
>
>* [This Markdown cheatsheet](https://github.com/gitlabhq/gitlabhq/blob/master/doc/markdown/markdown.md)
>* For sequence diagrams [https://www.websequencediagrams.com/](https://www.websequencediagrams.com/)
>* If you really want fancy boxes [Draw.io](https://www.draw.io/)
>* If you want to edit markdown try [http://dillinger.io/](http://dillinger.io/) or [Light Paper](http://www.ashokgelal.com/lightpaper-for-mac/)

## Questions to consider

For new components:

* do we need a new code repository?
* what is the project structure (e.g. subprojects, client/API/service split)?
* what are the recommended techs?
    * summarise techs and purpose, e.g. "JerseyClient, for HTTP API client calls"
    * include brief justification for different techs for same behaviours we already have
    * flag up any commercial or GPL licenses for new techs
* how will the project be built as part of CI, and where does it fit in the pipeline?

For downstream interface points:

* does this need new endpoints or updates to existing ones?
* do we need new request/response objects?
* are we following project convention with paths, params and HTTP verbs?
* how can we handle failure, or unacceptably slow responses of the downstream endpoint?
* *has this actually been agreed with the team/organisation responsible for the downstream client/service?*

Also ask yourself these questions about your design:

* has everyone been involved in the discussion (dev, ops, qa, sec, ba etc.)?
* how does this meet the user need?
* does this design change the physical architecture?
* how will this change be deployed and configured?
* how will this be performance tested against realistic demand/live data?
* how can this be scaled to handle double the demand? (Up? Out?)
* how do the components involved react to individual or wholesale failure?
* how will errors and exceptions be handled and logged?
* how will this part of the service be maintained, debugged or operated while live?
* have you tied in to centralised logging and monitoring?
* do we need new firewall rules or other changes to existing infrastructure?
* will there be DB updates or data migrations?


## Design Comments

1 - Track questions and issues including person asking question, and responses.

RH: Should we include tags for task tracker stories / journeys? Worth thinking about...

HC: Where do we track options/technologies which were considered and rejected and why they were rejected? Useful to have a history.
In comments, or by creating an ODP with a status of 'on hold'