Decision
Create a log file containing a record per resource and if it's processed or not, along with the factors used in that decision.

Reason
While in phase 1 we are only operating at a per collection level, we may wish to operate at a finer granularity in the future. Having the log per-resource also gives us an idea of the number of resources processed (or not) - although admittedly this could be added to a per-dataset table. By having the different factors that influence the process or not decision split out, manual checking can be carried out, and the log can be consulted to see why a given resource was processed (or not).

Decision
Add a 'gatekeeper' stage after the collection has run.

Reason
This is the earliest point at which the decision to process or not can be made. We need to check for any new resources before we can determine if the collection can be processed or not. This is also a convenient point to add another step (which should be part of digital-land-python).

Decision
Use git to download specification and configuration, rather than the raw.gitlab URL.

Reason
We need to find when these files were last changed. This info is in the git log, but that's not easily accessible outside of a checkout. Rather than go through hoops to find the last change, we can git clone the repo and check the log directly. This should be easier to code, understand, test and clearer to the reader. By using a shallow clone, we can minimize the size (and time) required.

By cloning config in this way, we can also process data in the pipeline in the same way as it would be done locally in the config repo. This will remove the need for various "this or that" checks that are currently in place to support running via the config dir, or the ...-collection repos. With the move to AWS the ...-collection repos are redundant anyway, so having one way to do it makes the code cleaner and easier to work with.




