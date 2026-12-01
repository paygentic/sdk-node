# CreditPoolLedgerGrant

## Example Usage

```typescript
import { CreditPoolLedgerGrant } from "@paygentic/sdk/models";

let value: CreditPoolLedgerGrant = {
  id: "<id>",
  expiresAt: new Date("2024-07-15T17:37:38.379Z"),
  conversionRate: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | The grant's own expiry, or null if it never expires.                                          |
| `conversionRate`                                                                              | *string*                                                                                      | :heavy_check_mark:                                                                            | The pool's pricing-unit conversion rate ($ per credit), as a decimal string.                  |