# Diagnostic queries
## Get list of recent long-running queries

```sql
SELECT type, event_time, query_duration_ms, read_rows,
       formatReadableSize(read_bytes) as read_size,
       result_rows,
       formatReadableSize(result_bytes) as result_size,
       formatReadableSize(memory_usage) as memory,
       query, query_id
FROM system.query_log
WHERE query LIKE '%1=1%'
  AND query NOT LIKE '%query_log%'
  AND type = 'QueryFinish'
order by query_start_time desc limit 5;
```

### Show currently running query processes

`SELECT elapsed, query, * FROM system.processes`

### Recommended reading

- https://www.slideshare.net/Altinity/clickhouse-query-performance-tips-and-tricks-by-robert-hodges-altinity-ceo