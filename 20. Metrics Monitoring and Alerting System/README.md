# Chapter 20: Metrics Monitoring and Alerting System

## Introduction
This chapter designs a highly scalable **metrics monitoring and alerting system**. Such a system is needed to keep a service highly available and reliable.

---

## Step 1: Understand the Problem and Establish Design Scope
"Metrics monitoring system" can mean a lot of things. You don't want to design a logs aggregation system when the interviewer only cares about infra metrics.

Clarifying questions first:
 - C: Who are we building the system for? An in-house monitoring system for a big tech company or a SaaS like DataDog?
 - I: Internal use only.
 - C: Which metrics do we want to collect?
 - I: Operational system metrics: CPU load, memory, data disk space. Also high-level metrics like requests per second. Business metrics are not in scope.
 - C: What is the scale of the infrastructure we're monitoring?
 - I: 100mil daily active users, 1000 server pools, 100 machines per pool.
 - C: How long should we keep the data?
 - I: Assume 1y retention.
 - C: May we reduce metrics data resolution for long-term storage?
 - I: Keep newly received metrics for 7 days. Roll them up to 1m resolution for the next 30 days. After that, roll them up to 1h resolution.
 - C: What are the supported alert channels?
 - I: Email, phone, PagerDuty or webhooks.
 - C: Do we need to collect logs such as error or access logs?
 - I: No.
 - C: Do we need to support distributed system tracing?
 - I: No.

### **High-level requirements and assumptions**
The infrastructure being monitored is large-scale:
 - 100mil DAU
 - 1000 server pools * 100 machines * ~100 metrics per machine -> ~10mil metrics
 - 1-year data retention
 - Retention policy: raw for 7d, 1-minute resolution for 30d, 1h resolution for 1y

Metrics to monitor include:
 - CPU load
 - Request count
 - Memory usage
 - Message count in message queues

### **Non-functional requirements**
 - **Scalability**: scales to more metrics and alerts
 - **Low latency**: low query latency for dashboards and alerts
 - **Reliability**: highly reliable so alerts aren't missed
 - **Flexibility**: new technologies can be integrated easily later

Out of scope:
 - **Log monitoring**: the ELK stack is very popular for this
 - **Distributed system tracing**: collecting data about a request's lifecycle as it flows through multiple services in the system

---

## Step 2: Propose High-Level Design and Get Buy-In

### **Fundamentals**
A metrics monitoring and alerting system has five core components:

<div style="margin-left:3rem">
    <img src="./images/metrics-monitoring-core-components.png" alt="metrics-monitoring-core-components" width="500" />
</div>

 - **Data collection**: collect metrics data from different sources
 - **Data transmission**: transfer data from the sources to the monitoring system
 - **Data storage**: organize and store incoming data
 - **Alerting**: analyze incoming data, detect anomalies and generate alerts
 - **Visualization**: show data in graphs, charts, etc

### **Data model**
Metrics data is usually recorded as a time-series: a set of values with timestamps.
A series is identified by a name and an optional set of tags.

Example 1 - What is the CPU load on production server instance i631 at 20:00?

<div style="margin-left:3rem">
    <img src="./images/metrics-example-1.png" alt="metrics-example-1" width="500" />
</div>

The data can be identified by this table:

<div style="margin-left:3rem">
    <img src="./images/metrics-example-1-data.png" alt="metrics-example-1-data" width="500" />
</div>

The time series is identified by the metric name, the labels, and a single point at a specific time.

Example 2 - What is the average CPU load across all web servers in the us-west region for the last 10min?

```
CPU.load host=webserver01,region=us-west 1613707265 50

CPU.load host=webserver01,region=us-west 1613707265 62

CPU.load host=webserver02,region=us-west 1613707265 43

CPU.load host=webserver02,region=us-west 1613707265 53

...

CPU.load host=webserver01,region=us-west 1613707265 76

CPU.load host=webserver01,region=us-west 1613707265 83
```

This is sample data we might pull from storage to answer that question.
The average CPU load is the average of the values in the last column.

The format above is called the line protocol. Many popular monitoring tools use it, eg Prometheus and OpenTSDB.

What every time series consists of:

<div style="margin-left:3rem">
    <img src="./images/time-series-data-example.png" alt="time-series-data-example" width="500" />
</div>

A good way to picture the data:

<div style="margin-left:3rem">
    <img src="./images/time-series-data-viz.png" alt="time-series-data-viz" width="500" />
</div>

 - The x axis is time
 - The y axis is the dimension you're querying, eg metric name, tag, etc.

The access pattern is write-heavy with spiky reads. We collect a lot of metrics, but they're read infrequently, though in bursts, eg during an incident.

The data storage system is the core of this design.
 - Using a general-purpose database isn't recommended. You could get good scale \w expert-level tuning, though.
 - A NoSQL database can work in theory, but it's hard to devise a scalable schema for storing and querying time-series data.

Many databases are built specifically for time-series data. Many have custom query interfaces that make querying time-series data effective.
 - OpenTSDB is a distributed time-series database, but it's built on Hadoop and HBase. Without that infrastructure already provisioned, it's hard to adopt.
 - Twitter uses MetricsDB, Amazon offers Timestream.
 - The two most popular time-series databases are InfluxDB and Prometheus.
 - Both are designed for large volumes of time-series data, and both are based on in-memory cache + on-disk storage.

Example of InfluxDB scale: more than 250k writes per second on 8 cores and 32gb RAM:

<div style="margin-left:3rem">
    <img src="./images/influxdb-scale.png" alt="influxdb-scale" width="500" />
</div>

You aren't expected to know the internals of a metrics database. It's niche knowledge. You might get asked only if it's on your resume.

For the interview it's enough to know that metrics are time-series data and to know the popular time-series databases, like InfluxDB.

A nice property of time-series databases is efficient aggregation and analysis of large amounts of time-series data by labels.
InfluxDB, for example, builds an index for each label.

Keep label cardinality low, though, ie don't use too many unique labels.

### **High-level Design**

<div style="margin-left:3rem">
    <img src="./images/high-level-design.png" alt="high-level-design" width="500" />
</div>

 - **Metrics source**: application servers, SQL databases, message queues, etc.
 - **Metrics collector**: gathers metrics data and writes it to the time-series database
 - **Time-series database**: stores metrics as time-series. Has a custom query interface for analyzing large amounts of metrics.
 - **Query service**: makes it easy to query and retrieve data from the time-series DB. Could be dropped entirely if the DB's own interface is powerful enough.
 - **Alerting system**: sends alert notifications to the alerting destinations.
 - **Visualization system**: shows metrics as graphs/charts.

---

## Step 3: Design Deep Dive
Deep dive into the more interesting parts of the system.

### **Metrics collection**
For metrics collection, occasional data loss is acceptable. Clients can fire and forget.

<div style="margin-left:3rem">
    <img src="./images/metrics-collection.png" alt="metrics-collection" width="500" />
</div>

Two ways to collect: pull or push.

What the pull model might look like:

<div style="margin-left:3rem">
    <img src="./images/pull-model-example.png" alt="pull-model-example" width="500" />
</div>

Here the metrics collector needs an up-to-date list of services and metrics endpoints.
Zookeeper or etcd can serve that purpose (service discovery).

Service discovery holds configuration rules about when and where to collect metrics from:

<div style="margin-left:3rem">
    <img src="./images/service-discovery-example.png" alt="service-discovery-example" width="500" />
</div>

The metrics collection flow in detail:

<div style="margin-left:3rem">
    <img src="./images/metrics-collection-flow.png" alt="metrics-collection-flow" width="500" />
</div>

 - The metrics collector fetches configuration metadata from service discovery: pulling interval, IP addresses, timeout & retry params.
 - It pulls metrics data via a pre-defined http endpoint (eg `/metrics`). Usually a client library handles this.
 - Alternatively, the collector can register a change event notification with service discovery, to be told when a service endpoint changes.
 - Or the collector can poll periodically for changes to the endpoint configuration.

At our scale one metrics collector isn't enough. There must be multiple instances.
They also need some synchronization so two collectors don't collect the same metrics twice.

One solution: put collectors and servers on a consistent hash ring and assign each set of servers to a single collector:

<div style="margin-left:3rem">
    <img src="./images/consistent-hash-ring.png" alt="consistent-hash-ring" width="500" />
</div>

In the push model, services push their metrics to the metrics collector themselves:

<div style="margin-left:3rem">
    <img src="./images/push-model-example.png" alt="push-model-example" width="500" />
</div>

Typically a collection agent is installed alongside the service instances.
The agent collects metrics from the server and pushes them to the metrics collector.

<div style="margin-left:3rem">
    <img src="./images/metrics-collector-agent.png" alt="metrics-collector-agent" width="500" />
</div>

With this model we can aggregate metrics before sending them to the collector, which cuts the volume of data the collector processes.

On the other hand, the collector can reject push requests if it can't handle the load.
So put the collector in an auto-scaling group behind a load balancer.

Which one is better? Both have trade-offs and real systems use both:
 - Prometheus uses a pull architecture
 - Amazon Cloud Watch and Graphite use a push architecture

Main differences between push and pull:
|                                        | Pull                                                                                                                                                                                                    | Push                                                                                                                                                                                                                                    |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Easy debugging                         | The /metrics endpoint on application servers used for pulling metrics can be used to view metrics at any time. You can even do this on your laptop. Pull wins.                                          | If the metrics collector doesn't receive metrics, the problem might be caused by network issues.                                                                                                                                        |
| Health check                           | If an application server doesn't respond to the pull, you can quickly figure out if an application server is down. Pull wins.                                                                           | If the metrics collector doesn't receive metrics, the problem might be caused by network issues.                                                                                                                                        |
| Short-lived jobs                       |                                                                                                                                                                                                         | Some of the batch jobs might be short-lived and don't last long enough to be pulled. Push wins. This can be fixed by introducing push gateways for the pull model [22].                                                                 |
| Firewall or complicated network setups | Having servers pulling metrics requires all metric endpoints to be reachable. This is potentially problematic in multiple data center setups. It might require a more elaborate network infrastructure. | If the metrics collector is set up with a load balancer and an auto-scaling group, it is possible to receive data from anywhere. Push wins.                                                                                             |
| Performance                            | Pull methods typically use TCP.                                                                                                                                                                         | Push methods typically use UDP. This means the push method provides lower-latency transports of metrics. The counterargument here is that the effort of establishing a TCP connection is small compared to sending the metrics payload. |
| Data authenticity                      | Application servers to collect metrics from are defined in config files in advance. Metrics gathered from those servers are guaranteed to be authentic.                                                 | Any kind of client can push metrics to the metrics collector. This can be fixed by whitelisting servers from which to accept metrics, or by requiring authentication.                                                                   |

No clear winner. A large organization probably has to support both, and sometimes a push agent can't be installed at all.

### **Scale the metrics transmission pipeline**

<div style="margin-left:3rem">
    <img src="./images/metrics-transmission-pipeline.png" alt="metrics-transmission-pipeline" width="500" />
</div>

The metrics collector runs in an auto-scaling group, whether we use push or pull.

If the time-series DB is down, though, data can be lost. To mitigate that, add a queuing mechanism:

<div style="margin-left:3rem">
    <img src="./images/queuing-mechanism.png" alt="queuing-mechanism" width="500" />
</div>

 - Metrics collectors push metrics data into kafka
 - Consumers or stream processing services such as Apache Storm, Flink or Spark process the data and push it to the time-series DB

Advantages:
 - Kafka is a highly reliable, scalable distributed message platform
 - It decouples data collection from data processing
 - It prevents data loss by retaining the data in Kafka

Kafka can be configured with one partition per metric name, so consumers can aggregate data by metric name.
To scale further, partition by tags/labels too, and categorize/prioritize metrics so the important ones are collected first.

<div style="margin-left:3rem">
    <img src="./images/metrics-collection-kafka.png" alt="metrics-collection-kafka" width="500" />
</div>

The main downside of Kafka here is the maintenance/operation overhead.
An alternative is a large-scale ingestion system like [Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf).
You can argue it's as scalable as Kafka for queuing.

### **Where aggregations can happen**
Metrics can be aggregated in several places, each with trade-offs:
 - **Collection agent**: the client-side agent only supports simple aggregation logic. Eg collect a counter for 1m and send it to the metrics collector.
 - **Ingestion pipeline**: to aggregate before writing to the DB, we need a stream processing engine like Flink. This reduces write volume, but we lose data precision because raw data isn't stored.
 - **Query side**: aggregate when running queries through the visualization system. No data loss, but queries can be slow because of the amount of data processing.

### **Query Service**
A separate query service decouples the visualization and alerting systems from the database. That means the DB can be swapped without touching the clients.

A cache layer here reduces load on the time-series database:

<div style="margin-left:3rem">
    <img src="./images/cache-layer-query-service.png" alt="cache-layer-query-service" width="500" />
</div>

We can also skip the query service altogether, since most visualization and alerting systems have plugins that integrate with most time-series databases.
With a well-chosen time-series DB, we might not need our own caching layer either.

Most time-series DBs don't support SQL, because it's ineffective for querying time-series data. Here's an SQL query that computes an exponential moving average:

```
select id,
       temp,
       avg(temp) over (partition by group_nr order by time_read) as rolling_avg
from (
  select id,
         temp,
         time_read,
         interval_group,
         id - row_number() over (partition by interval_group order by time_read) as group_nr
  from (
    select id,
    time_read,
    "epoch"::timestamp + "900 seconds"::interval * (extract(epoch from time_read)::int4 / 900) as interval_group,
    temp
    from readings
  ) t1
) t2
order by time_read;
```

The same query in Flux, the query language used in InfluxDB:

```
from(db:"telegraf")
  |> range(start:-1h)
  |> filter(fn: (r) => r._measurement == "foo")
  |> exponentialMovingAverage(size:-10s)
```

### **Storage layer**
Choose the time-series database carefully.

Research published by Facebook found that ~85% of queries to the operational store were for data from the past 26h.

A database that takes advantage of this property can perform much better. InfluxDB is one such option.

Whichever database we pick, a few optimizations apply.

Data encoding and compression can shrink the data a lot. A good time-series database usually has these built in.

<div style="margin-left:3rem">
    <img src="./images/double-delta-encoding.png" alt="double-delta-encoding" width="500" />
</div>

In the example above, instead of storing full timestamps, we store timestamp deltas.

Another technique is down-sampling: converting high-resolution data to low-resolution to save disk space.

Use it for old data, with rules that data scientists can configure, eg:
 - 7d - no down-sampling
 - 30d - down-sample to 1min
 - 1y - down-sample to 1h

For example, a 10-second resolution metrics table:
| metric | timestamp            | hostname | Metric_value |
|--------|----------------------|----------|--------------|
| cpu    | 2021-10-24T19:00:00Z | host-a   | 10           |
| cpu    | 2021-10-24T19:00:10Z | host-a   | 16           |
| cpu    | 2021-10-24T19:00:20Z | host-a   | 20           |
| cpu    | 2021-10-24T19:00:30Z | host-a   | 30           |
| cpu    | 2021-10-24T19:00:40Z | host-a   | 20           |
| cpu    | 2021-10-24T19:00:50Z | host-a   | 30           |

down-sampled to 30-second resolution:
| metric | timestamp            | hostname | Metric_value (avg) |
|--------|----------------------|----------|--------------------|
| cpu    | 2021-10-24T19:00:00Z | host-a   | 15.3               |
| cpu    | 2021-10-24T19:00:30Z | host-a   | 26.7               |

Finally, cold storage can hold old data that's no longer used. It costs much less.

### **Alerting system**

<div style="margin-left:3rem">
    <img src="./images/alerting-system.png" alt="alerting-system" width="500" />
</div>

Configuration is loaded to cache servers. Rules are typically written in YAML. Example:

```
- name: instance_down
  rules:

  # Alert for any instance that is unreachable for >5 minutes.
  - alert: instance_down
    expr: up == 0
    for: 5m
    labels:
      severity: page
```

The alert manager fetches alert configurations from the cache. Based on the rules, it also calls the query service at a predefined interval.
If a rule is met, an alert event is created.

The alert manager also does:
 - Filtering, merging and deduplicating alerts. Eg if an alert for a single instance fires multiple times, only one alert event is generated.
 - Access control: only certain people should be able to manage alerts
 - Retry: it makes sure the alert is propagated at least once.

The alert store is a key-value database, like Cassandra, that keeps the state of all alerts. It makes sure a notification is sent at least once.
Once an alert is triggered, it's published to Kafka.

Finally, alert consumers pull alerts from Kafka and send notifications to the channels: email, text message, PagerDuty, webhooks.

In practice there are many off-the-shelf alerting systems. It's hard to justify building your own.

### **Visualization system**
The visualization system shows metrics and alerts over a time period. A dashboard built with Grafana:

<div style="margin-left:3rem">
    <img src="./images/grafana-dashboard.png" alt="grafana-dashboard" width="500" />
</div>

A good visualization system is very hard to build. It's hard to justify not using an off-the-shelf solution like Grafana.

---

## Step 4: Wrap up
The final design:

<div style="margin-left:3rem">
    <img src="./images/final-design.png" alt="final-design" width="500" />
</div>
