# Taken

The outcome once the discount is taken by marking a bank payment paid with the discounted `amount`; null until then. The invoice's totals and document do not change: this holds what was received.

## Example Usage

```typescript
import { Taken } from "@paygentic/sdk/models";

let value: Taken = {
  amountReceived: "<value>",
  receivedAt: new Date("2025-05-01T05:39:04.011Z"),
  filing: "needs_manual_filing",
};
```

## Fields

| Field                                                                                                                                                                           | Type                                                                                                                                                                            | Required                                                                                                                                                                        | Description                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `amountReceived`                                                                                                                                                                | *string*                                                                                                                                                                        | :heavy_check_mark:                                                                                                                                                              | The amount received, in the invoice's currency.                                                                                                                                 |
| `receivedAt`                                                                                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                   | :heavy_check_mark:                                                                                                                                                              | When the payment was received. The same instant as the invoice's `paidAt`.                                                                                                      |
| `filing`                                                                                                                                                                        | [models.Filing](../models/filing.md)                                                                                                                                            | :heavy_check_mark:                                                                                                                                                              | Whether the tax records of the discount are filed with Quaderno: `pending` until filed, `filed` when done, `needs_manual_filing` when Quaderno refused and you file it by hand. |