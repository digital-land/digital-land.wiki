When working across our applications, processes and packages you will at some stage need to deploy code across our development, staging and production environment. While this process may change across different repositories this page contains some generalised guidance that can be applied in different areas. We use Continuous deployment to minimise the work needed by developers.

## Deploying an application

Across our service there are currently three main applications (if something is named wrong please update!):

* Planning data Platform - the main website you'll find at [planning.data.gov.uk]
* Providers Service - a set of tools to help data providers provide urls for us to collect data from. can be found at [check.planning.data.gov.uk]
* Async Processor API - Not visible on the internet this app connects to a message que and worker processors to complete tasks asynchronously as needed

For each of these there two processes:

* Deploying to the Development Environment - allows a developer to push more experimental code from the branch they are developing on to test it out
* Deploying to the Development, Staging and Production Environment - when a branch is merged into main there is a process that ensures it is deployed to development and staging before finally being released to production.

### Deploying to development

