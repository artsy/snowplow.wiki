# Development

## Local tips

To contribute back to snowplow, using [sparse checkouts](http://jasonkarns.com/blog/subdirectory-checkouts-with-git-sparse-checkout/) is convenient. This will let you only copy the directory/app within snowplow to your local machine.

## Where to PR

We manage different apps under different branches. Basically the grammar is `"#{app_name}-master"` for branches that will be deployed.

- `scala-kinesis-enrich-master`
- `scala-stream-collector-master`
- `kinesis-redshift-sink-master`
- `scala-common-enrich-master`
