# Snowplow at Artsy

A consolidated events stream in several apps.

If you are looking for information on how to consume the event stream, please see [the resistance wiki](https://github.com/artsy/resistance/wiki/Reading-from-Snowplow).

Note the 'Artsy Snowplow' sidebar on the right below the 'Pages' sidebar. See official snowplow wiki [here](https://github.com/snowplow/snowplow/wiki)

## The Apps we use

---

> **Note:** You will only find a deployable version of each app on its own
> app-specific branch. The name of this branch is `"#{app_name}-master"` (Ex: `
> scala-stream-collector-master`). See [below](https://github.com/artsy/snowplow/wiki#a-note-on-repo-organization) for why.

> The changes to the apps here cannot be found in the [snowplow/snowplow][ss]
> master branch. Some of these changes are frozen in [PRs to snowplow master](https://github.com/snowplow/snowplow/pulls)
> (as of the time of this wiki's writing).

---

1. Tracker (embedded JS/Ruby code)
  - right now we primarily use the standard `javascript-tracker` in our node apps
2. Collector (scala web process on heroku)
  - specifically `scala-stream-collector`
3. Enricher (scala worker on heroku)
  - specifically `scala-kinesis-enrich`
4. Storage (java worker on heroku)
  - specifically `kinesis-redshift-sink`

Read more under ["About the flow"](https://github.com/artsy/snowplow/wiki/The-Event-Flow-in-Detail)

## A note on repo organization

The [official snowplow source repo][ss] contains many (>20) deployable apps, breaking heroku's 1-repo-1-app paradigm. For this reason, source management can be complicated.

Please see the Development and Deployment sections

[ss]: https://github.com/snowplow/snowplow