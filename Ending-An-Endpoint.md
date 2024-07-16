---
:warning: We are currently attempting to centralise both pipeline and collection configuration files. This process is very similar for both 
centralised and non-centralised collections the only difference is the change in the location of the endpoint csv. 
See for a list of collections that we are working on.
---

# Ending An Endpoint

This is needed whenever an endpoint is consistently failing or an LPA want’s to change to us getting the data from a different source.
this process does not remove the record of an endpoint but it stops the collector from attempting to retrieve new resources from it.

#### 1. Identify and end endpoint

You’ll need to identify the endpoint your looking to remove. The minimum information you’ll need is either the `endpoint-url` e.g. `https://raw.githubusercontent.com/digital-land/ancient-woodland-collection/main/data/ancient-woodland-status.csv` or the `endpoint` (hash) e.g. `f22b13c88a6c367b06e4c80aa61cb1620d7ca03193daeb6c5f65d014d16c6d2e`
Using either fo these fields you can navigate to the the appropriate endpoint.csv (either in the individual collection repo or the config repo for centralised collections) and add an end-date to the line.
The end-date must have the format `YYYY-MM-DD` otherwise it can cause errors further down the pipeline.
Note: editing the endpoint.csv can either be done by cloning the specific collection repo or by editing it in the browser via github’s ui

#### 2. Identify and end sources

Sources are dependant on endpoints so they should have end-dates added as well. This can easily be done by locating the relevant lines in the `source.csv` which have the endpoint hash associated with them.
As above the end-date must have the format `YYYY-MM-DD` otherwise it can cause errors further down the pipeline.
Note: remember there may be multiple sources for one endpoint!

#### 3. Optional - Stop old resources processing

When removing an endpoint there is an important question that needs to be asked. Should we still process resources collected from this endpoint?
The majority of the time the answer to this will be yes. For example if we have collected 2022 brownfield land data for an LPA and we need to change to a 2023 endpoint then we still want to keep the 2022 data in our system.
Identify the resource hashes for the endpoint your removing and follow the retire a resource process1

---
**Process Review**

Everything else is done so it's worth reviewing this process and seeing if there's
anyway we can improve it!

---

## Using the retire_endpoints_and_sources script
There's now a script which can be used to retire endpoints and sources when given a csv of endpoints, sources and their respective collections. 

1. Ensure you pull the latest version of the config repository, have run `make init` recently, and have a venv running.
2. Create a csv file in the root of the config repository which contains the columns: "collection", "endpoint", and "source". These are the endpoints/sources you're aiming to retire, please note you may have multiple source hashes per endpoint hash. You can create this csv however you'd like, the easiest way is likely creating a datasette query filtering on what you'd like to retire and then export it as a csv. 
For example if you'd like to remove historic endpoints, which have been giving a non-200 response for longer than 5 days, have not been retired, are currently giving a 400-type response, and were added over a year ago you would use this [query](https://datasette.planning.data.gov.uk/digital-land?sql=WITH+unique_endpoints+AS+%28%0D%0A++SELECT%0D%0A++++collection%2C%0D%0A++++endpoint%2C%0D%0A++++name%2C%0D%0A++++MAX%28latest_log_entry_date%29+AS+latest_200_log_entry_date%2C%0D%0A++++MIN%28endpoint_entry_date%29+AS+endpoint_entry_date%0D%0A++FROM%0D%0A++++reporting_historic_endpoints%0D%0A++WHERE%0D%0A++++%28%0D%0A++++++%22endpoint_end_date%22+is+null%0D%0A++++++OR+%22endpoint_end_date%22+%3D+%22%22%0D%0A++++%29%0D%0A++++AND+%22endpoint_entry_date%22+%3C+DATE%28%27now%27%2C+%27-1+year%27%29%0D%0A++++AND+%22status%22+LIKE+%224%25%22%0D%0A++GROUP+BY%0D%0A++++collection%2C+endpoint%2C+name%0D%0A%29%2C%0D%0Alatest_log_entry+AS+%28%0D%0A++SELECT%0D%0A++++endpoint%2C%0D%0A++++MAX%28latest_log_entry_date%29+AS+latest_200_log_entry_date%0D%0A++FROM%0D%0A++++reporting_historic_endpoints%0D%0A++WHERE%0D%0A++++status+%3D+%27200%27%0D%0A++GROUP+BY%0D%0A++++endpoint%0D%0A%29%0D%0ASELECT%0D%0A++ue.collection%2C%0D%0A++ue.endpoint%2C%0D%0A++ue.name%2C%0D%0A++ue.endpoint_entry_date%2C%0D%0A++s.source%0D%0AFROM%0D%0A++unique_endpoints+ue%0D%0A++LEFT+JOIN+source+s+ON+ue.endpoint+%3D+s.endpoint%0D%0A++LEFT+JOIN+latest_log_entry+l+ON+ue.endpoint+%3D+l.endpoint%0D%0AWHERE%0D%0A++%28%0D%0A++++l.latest_200_log_entry_date+%3C+DATE%28%27now%27%2C+%27-5+day%27%29%0D%0A++++OR+l.latest_200_log_entry_date+IS+NULL%0D%0A++%29%0D%0AORDER+BY%0D%0A++ue.collection%2C%0D%0A++ue.endpoint%2C%0D%0A++l.latest_200_log_entry_date).
3. Run `digital-land retire-endpoints-and-sources {PATH_TO_CSV}`
4. Push the adjusted endpoint and source files.

Please note that the script doesn't retire resources, but this could be functionality added as an optional argument in future.