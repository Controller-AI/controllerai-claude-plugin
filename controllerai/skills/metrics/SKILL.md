---
name: metrics
description: Metrics in Controller AI, the numbers a company tracks over time (revenue, CAC, signups, tickets closed), either from recorded observations or read live from a Cube semantic layer. Check metrics before brain_ask whenever someone asks how a tracked company number or KPI is doing, wants to track a new number, record or correct values, query a metric by day, week, month or dimension, share a metric, or have a workflow record or read one.
---

# Metrics

A metric is a number the company tracks over time. Each metric has a definition and either stores recorded values
(observations) that queries aggregate per period, or reads live from a Cube semantic-layer measure (`source: "cube"`).
People, agents and workflows all read and record into the same definitions, and everyone a metric is shared with reads
the same numbers. Check `metric_list` before `brain_ask` for tracked company KPIs.

## The definition

| Field | Meaning |
| --- | --- |
| `key` | Its id, such as `dtc_revenue`. Made from the name; it never changes and is never reused. |
| `name`, `description` | What it measures and how it is worked out. Write the description so a new teammate could check the number. |
| `aggregation` | How values add up in a period: `sum`, `count`, `unique_count`, `avg`, `min`, `max` or `latest`. It never changes. |
| `format`, `currency` | How values read: `number`, `currency` (with a code such as `USD`) or `percent` (0.25 reads as 25%). |
| `direction` | Whether up is good: `higher`, `lower` or `neutral`. |
| `period`, `timeZone` | The period it is usually read per (`day` to `year`) and the zone periods start in. The zone is fixed once it has values. |
| `dimensions` | Up to 10 ways to split it, such as `channel` or `region`. A value can only use declared dimensions. |

Pick the aggregation from what one recorded value is:

- One event or amount (an order, a refund): `sum` of amounts, or `count` of events.
- Something to count once (a customer id): `unique_count`; the value is the id.
- A level at a moment (inventory, headcount, a balance): `latest`. Per period it takes the last value of each
  combination of dimensions, then adds those up.
- A reading to average or bound (a score, a response time): `avg`, `min` or `max`.

## Metrics read from Cube

A metric can read its values live from a Cube semantic layer instead of recorded values (`source: "cube"`). Cube's
measure decides how values combine, so it has no `aggregation`, and nobody records into it. To make one:

1. Find the view and members with the Cube integration's list views and describe view actions.
2. `metric_create {source: "cube", cube: {connectionId, view, measure, segments?, filters?, dimensions?}, timeZone, period}`.
   Add the segments and filters the number always needs (an attribution model, a storefront), and up to 10 view
   dimensions people may split it by. Name, description and format come from the measure when left out.
3. Set `timeZone` to the zone Cube's dates are in. Cube reads ranges in it as they are stored, never converted.

Queries, the headline and sharing work as for any metric. People it is shared with read it through its owner's
connection, so share only what they may see. For the same reason only the owner changes `cube`, including moving it to
another connection when its connection is removed.

## Recording

`metric_record {key, observations: [{value, time?, dimensions?, note?, key?}]}`, up to 500 at a time, all or nothing.

- `time` defaults to now. A date such as `2026-12-05` means midnight in the metric's time zone; a time with no zone
  is local to it too.
- A `key` makes recording safe to repeat: the same key again replaces the earlier value instead of adding one. Use
  the source's id (an order id, or the metric and date for a daily total).
- To remove a wrong value, `metric_observation_void` it; it then counts nowhere. Correct a value by voiding it and
  recording the right one, or by recording again with the same key.

In a workflow, the Metric integration's **Record metric** step does the same. By default a value for the same time and
dimensions replaces the one that step recorded before, so reruns don't double count. With Time left empty, a manual or
scheduled run stands for its day (a rerun the same day replaces), and a run an event started adds its own value. Set it
to add every value for several values in one run. **Query metric** reads values for the steps after it.

## Reading

- `metric_list` shows the metrics the person can see, each with its current and previous period and the change.
- `metric_query {key, granularity?, from?, to?, periods?, groupBy?, filters?}` returns one row per period (empty periods as
  `null`), or per period and dimension value when split. `granularity: "total"` gives one number for the range.
  `periods: 12` gives the last 12 whole periods, the current one included; with no range it returns 12 months, 12
  weeks, 30 days, 8 quarters or 5 years.
- `metric_observations` lists the recorded values themselves, newest first, with who or which workflow recorded
  each. Use it to check where a number came from.

Quote numbers with their period label and the metric's name, as the query returns them.

## Who can do what

The person who creates a metric owns it. They share it as `view` or `record` with people, groups or everyone
(`metric_share_get`, `metric_share_set`). Admins can manage metrics that are shared with anyone. A metric nobody shared
with the person is reported as not found. Defining, changing, deleting, voiding and sharing need the person's yes
first, as the `controller-ai` skill describes; recording what they asked to record is the confirmation.
