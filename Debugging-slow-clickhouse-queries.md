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

## List of currently running queries

```sql
SELECT type, event_time,
       toUnixTimestamp(now64()) - toUnixTimestamp(query_start_time_microseconds) as duration_sec,
       read_rows,
       formatReadableSize(read_bytes) as read_size,
       result_rows,
       formatReadableSize(result_bytes) as result_size,
       formatReadableSize(memory_usage) as memory,
       query,
       query_id
FROM system.query_log as qs
INNER JOIN (
    SELECT query_id
    FROM system.query_log
    GROUP BY query_id
    HAVING COUNT(type = 'QueryFinish' ? 1 : NULL) = 0
) s ON (qs.query_id = s.query_id)
WHERE query NOT LIKE '%query_log%'
  AND type = 'QueryStart'
order by duration_sec desc
limit 10;
```

### Show currently running query processes

`SHOW PROCESSLIST`