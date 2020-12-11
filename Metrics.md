If we are data driven, does that mean we are passengers on Data's bus?

# Metrics

Let's meet the drivers:
- [Posthog Metrics on Grafana](https://metrics.posthog.net)
  - [Posthog Cloud](https://metrics.posthog.com/d/iffHpmSMz/posthog-cloud?orgId=1&refresh=10s&from=now-6h&to=now)
  - [Clickhouse Instance Health](https://metrics.posthog.com/d/rYdddlPWk/instance-health?orgId=1&refresh=1m&from=now-6h&to=now&var-DS_PROMETHEUS=Prometheus&var-job=clickhouse-node&var-node=ch1.posthog.net:9100&var-diskdevices=%5Ba-z%5D%2B%7Cnvme%5B0-9%5D%2Bn%5B0-9%5D%2B)
  - [Zookeeper](https://metrics.posthog.com/d/SDE76m7Zzz/zookeeper?orgId=1&refresh=5s&from=now-7d&to=now)
  - [Postgres](https://metrics.posthog.com/d/000000039/prod-postgres-db?orgId=1&refresh=10s)
  - [Redis](https://metrics.posthog.com/d/RpSjVqWMz/redis?orgId=1&refresh=5s)
- [Cloudwatch - For Service & ELB Peformance](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#cw:dashboard=Home)
- [Kafka on Heroku](https://dashboard.heroku.com/apps/posthog/datastores/df6ef655-23ee-4c22-98b1-700caca7bb0d)
- [Postgres on Heroku](https://data.heroku.com/datastores/56166304-6297-4dce-af64-a1536ea2197c)
