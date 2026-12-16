---
title: Watch the changes of a context
type: feature
authors:
  - IyeOnline
created: 2026-12-10T12:00:00.000000Z
---

The new `context_watch` operator emits one event for each entry that changes in
a lookup table, with the entry's `key`, its new `value`, and its `previous`
value. For a Bloom filter, it emits one event with the `key` for each key that
the filter didn't hold before. For example, you can forward new high-severity
indicators to Splunk:

```tql
context_watch "iocs"
where value.severity == "high"
to_splunk "https://splunk.example.com:8088", hec_token=secret("hec")
```

To run a pipeline for each change, use `each`. For example, you can search the
events you stored elsewhere for each new indicator. ClickHouse runs the `where`
as part of its query, so only the matching rows leave the database:

```tql
context_watch "iocs"
each {
  from_clickhouse table="flows"
  where dst_ip == $this.key
}
to_splunk "https://splunk.example.com:8088", hec_token=secret("hec")
```

Writing the same value to a key again doesn't produce an event. A pipeline sees
the changes made while it runs, and any number of pipelines can subscribe to the
same context. When you remove the context, or replace it with one of another
type, the pipeline fails.

A deployment now requires a constant context name for `context_update` and
`context_watch`: a string literal or a `let` binding of one.

The operator is Evolving: its name, arguments, and the events it emits may
still change in any release.
