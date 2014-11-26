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

Our solution is to create a unique branch for each deployable app, creating a `make deploy` for its deployment.

Please see the Development and Deployment sections for more details, but keep in mind:

The branches for different apps are completely separate, and will not be merged together in this repository. The commit history of each app is completely unrelated, and occasionally at a completely different point in time. The practices set up in this wiki are meant to work around the difficulties introduced by disparate apps being grouped in the same repository.

We have chosen not to break up the single snowplow repo of a collection of apps, into multiple repos each with one app, in order to stick with the [snowplow community][ss], and to be able to push/pull commits if necessary.

Suggestions for improvements are welcome!

[ss]: https://github.com/snowplow/snowplow