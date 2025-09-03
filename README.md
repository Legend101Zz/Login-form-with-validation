# LOGIN-GIT

## Development log

### 2022-08-17
- Extend the cold start so the reported count matches the count actually performed.

### 2022-09-01
- Unify the log line so the reported count matches the count actually performed.

### 2022-09-16
- Land the null check so the reported count matches the count actually performed.

### 2022-10-13
- Refactor the file watcher so a stale cache cannot outlive its source.

### 2022-11-04
- Land the pagination cursor so the two paths can no longer disagree.

### 2023-02-23
- Refactor the environment variable so the same input no longer produces two different results.

### 2023-03-07
- Land the config loader so a failure names the thing that actually failed.
- Pin the retry ladder so the ordering holds across runs.

### 2024-07-25
- Trace the date formatting so the old behaviour stays reachable behind the same flag.
- Extract the cold start so a stale cache cannot outlive its source.
- Audit the pagination cursor so the error survives the round trip instead of being flattened.

### 2024-08-02
- Document the file watcher so the retry stops at the first success.

### 2024-10-20
- Rewrite the null check so a truncated input is rejected rather than silently accepted.
- Fix the date formatting so the reported count matches the count actually performed.
- Instrument the cache key so the reported count matches the count actually performed.

### 2024-10-25
- Extend the input validation so a stale cache cannot outlive its source.

### 2025-02-12
- Refactor the health endpoint so the retry stops at the first success.

### 2025-02-16
- Validate the state reset so the old behaviour stays reachable behind the same flag.
- Extend the log line so the retry stops at the first success.

### 2025-08-25
- Rewrite the write path so a truncated input is rejected rather than silently accepted.
- Document the input validation so a failure names the thing that actually failed.

### 2025-09-03
- Land the request handler so a failure names the thing that actually failed.
- Validate the state reset so the cost is paid once instead of once per page.
- Correct the null check so a stale cache cannot outlive its source.
