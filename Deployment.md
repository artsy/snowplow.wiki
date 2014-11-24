## What is deployment for snowplow?

- `scala-kinesis-enrich-master`
- `scala-stream-collector-master`
- `kinesis-redshift-sink-master`
- [`scala-common-enrich-master`](https://github.com/artsy/snowplow/tree/scala-common-enrich-master)
  - To deploy is to `make deploy` under this branch, which pushes this **library** as a **fragment** to a git repo that `scala-kinesis-enrich-master` and `scala-stream-collector-master` will source.
