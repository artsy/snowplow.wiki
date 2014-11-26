# Snowplow at Artsy

A consolidated events stream in several apps.

If you are looking for information on how to consume the event stream, please see [the resistance wiki](https://github.com/artsy/resistance/wiki/Reading-from-Snowplow).

Note the 'Artsy Snowplow' sidebar on the right below the 'Pages' sidebar. See official snowplow wiki [here](https://github.com/snowplow/snowplow/wiki)

## The events flow

1. Tracker (embedded JS/Ruby code)
2. Collector (scala web process on heroku)
3. Enricher (scala worker on heroku)
4. Storage (java worker on heroku)

Read more under "About the flow"

## A note on repo organization

The [official snowplow source repo](https://github.com/snowplow/snowplow) contains many (>20) deployable apps, breaking heroku's 1-repo-1-app paradigm. For this reason, source management can be complicated.

Please see the Development and Deployment sections