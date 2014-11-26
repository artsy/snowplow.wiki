## What is deployment for snowplow?

- [`scala-kinesis-enrich-master`](https://github.com/artsy/snowplow/tree/scala-common-enrich-master)
  - run `make APP=snowplow-scala-kinesis-enrich deploy` to push this to a heroku APP. The Procfile declares a worker on heroku.
- `scala-stream-collector-master`
- `kinesis-redshift-sink-master`
- [`scala-common-enrich-master`](https://github.com/artsy/snowplow/tree/scala-common-enrich-master)
  - run `make deploy` under this branch, which pushes this **library** to a maven repository, in this case [Sonatype](https://oss.sonatype.org/content/repositories/snapshots/com/github/ilyakava/snowplow-common-enrich_2.10/). Other apps can then declare this library as a dependency.
  - To read why this strategy was chosen, see the Appendix.
