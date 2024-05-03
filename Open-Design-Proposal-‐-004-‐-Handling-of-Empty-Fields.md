# Open Design Proposal - 004 - Handling of Empty Fields
Author(s) -  [Chris Johns](mailto:cjohns@scottlogic.com)

## Introduction

The platform currently removes empty fields from the data during processing. This is usually, but not always, the required behavior. 

A scenario where this isn't the the required behavior is when a later resource has a blank end-date. See [This Ticket](https://trello.com/c/xtDuvX0z/1347-bug-nullable-fields-cannot-be-updated-to-blank)

## Status

Draft

 * Draft: proposal is still being authored and is not officially open for comment yet
 * Open: proposal is open for comment
 * Closed: proposal is closed for comment with implementation expected
 * On Hold: proposal is on hold due to concerns raised/project changes with implementation not expected

## Detail

### The difference between blank and missing data

One of the distinctions that needs to be made is between data that is not provided, and data that is provided as blank. An example for a CSV source is not having a column, vs having a column with an empty field.

In addition, we have some fields which can be expected to be empty - such as the end-date in the above example.

Detail of design section. You __might__ want to think about including:

:+1: A picture of the components affected by the design. Extra marks for nicely drawn cartoon pictures.
:+1: A description of how you are going to deploy and test the design.

>If you're about to include any of the following in your design, think again, then once more to be sure:
>
>:-1: Code. You haven't written any code yet :)
>:-1: Pseudocode. If you find yourself writing a complex algorithm then there's a slim chance you might need this. If in doubt, don't.
>:-1: Specification. This is about how it works (design), not about what is is (specification).


#### Nullable fields

In order to accommodate fields that must be present, but may be blank the specification needs to extended to reflect this. This can be done by adding an additional 'nullable" attribute to the field. If this is set to true then the field can contain blank values. If set to false (or not present) the field cannot contain blank values.

Blank values in a non-nullable field should be considered an issue.

#### Processing empty fields in the pipeline

Currently, the pipeline will remove any empty fields from the facts (done in the `FactPrunePhase`). This phase needs to be updated to take into account the nullability of the field.

#### Updating to blank

TBC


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