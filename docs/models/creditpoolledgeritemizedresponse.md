# CreditPoolLedgerItemizedResponse

## Example Usage

```typescript
import { CreditPoolLedgerItemizedResponse } from "@paygentic/sdk/models";

let value: CreditPoolLedgerItemizedResponse = {
  startingBalance: 3083.76,
  endingBalance: 714.53,
  entries: [],
  pagination: {
    limit: 513451,
    offset: 150252,
    total: 898024,
  },
};
```

## Fields

| Field                                                                                                                                                               | Type                                                                                                                                                                | Required                                                                                                                                                            | Description                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `startingBalance`                                                                                                                                                   | *number*                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                  | Pool's total balance at the requested window's `from`.                                                                                                              |
| `endingBalance`                                                                                                                                                     | *number*                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                  | Pool's total balance at the requested window's `to`.                                                                                                                |
| `entries`                                                                                                                                                           | [models.CreditPoolLedgerEntry](../models/creditpoolledgerentry.md)[]                                                                                                | :heavy_check_mark:                                                                                                                                                  | Committed ledger entries within the requested window, ordered oldest first.                                                                                         |
| `pending`                                                                                                                                                           | [models.CreditPoolLedgerPending](../models/creditpoolledgerpending.md)                                                                                              | :heavy_minus_sign:                                                                                                                                                  | An estimate of what no invoice has settled yet, as of `asOf`. It never changes `startingBalance` or `endingBalance`, and the `entryType` filter does not narrow it. |
| `pagination`                                                                                                                                                        | [models.OffsetPagination](../models/offsetpagination.md)                                                                                                            | :heavy_check_mark:                                                                                                                                                  | Offset-based pagination response.                                                                                                                                   |