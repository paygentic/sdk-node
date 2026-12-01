# Granularity

Roll the ledger up into calendar-aligned buckets (UTC) instead of itemized entries. Calendar periods with no activity are omitted from the response. A window of more than 800 buckets is refused with a 400 before any usage is read: `hour` allows at most 33 days, `day` and `month` the 366-day window limit. To see the individual entries behind a bucket, request the itemized ledger (omit `granularity`) with the same `entryType` filter and `from`/`to` narrowed to that bucket's `period`.

## Example Usage

```typescript
import { Granularity } from "@paygentic/sdk/models/operations";

let value: Granularity = "hour";
```

## Values

```typescript
"hour" | "day" | "month"
```