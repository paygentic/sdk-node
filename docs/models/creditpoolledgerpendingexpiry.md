# CreditPoolLedgerPendingExpiry

A grant void or expiry that an open or planned period can still draw down.

## Example Usage

```typescript
import { CreditPoolLedgerPendingExpiry } from "@paygentic/sdk/models";

let value: CreditPoolLedgerPendingExpiry = {
  kind: "void",
  at: new Date("2025-05-05T08:33:13.726Z"),
  amount: 3926.25,
  grant: {
    id: "<id>",
    expiresAt: new Date("2025-02-27T00:11:56.382Z"),
    conversionRate: "<value>",
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `kind`                                                                                        | [models.CreditPoolLedgerPendingExpiryKind](../models/creditpoolledgerpendingexpirykind.md)    | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `at`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `amount`                                                                                      | *number*                                                                                      | :heavy_check_mark:                                                                            | The estimated credits that lapse, positive or zero.                                           |
| `grant`                                                                                       | [models.CreditPoolLedgerGrant](../models/creditpoolledgergrant.md)                            | :heavy_check_mark:                                                                            | N/A                                                                                           |