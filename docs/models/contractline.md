# ContractLine

A line of a contract as stored: the rate, the quantity and the dates it bills on.

## Example Usage

```typescript
import { ContractLine } from "@paygentic/sdk/models";

let value: ContractLine = {
  id: "<id>",
  itemId: "<id>",
  billableMetricId: "<id>",
  copiedFromPriceId: "<id>",
  price: {
    model: "Jetta",
    properties: {
      "key": "<value>",
      "key1": "<value>",
      "key2": "<value>",
    },
  },
  quantity: "<value>",
  billingCadence: "<value>",
  paymentTerm: "in_arrears",
  billDate: null,
  startDate: new Date("2025-10-04T01:04:02.828Z"),
  endDate: new Date("2024-09-28T15:36:00.699Z"),
  billingAnchor: new Date("2025-12-25T10:46:41.507Z"),
  invoiceOffsetDays: 973408,
  featureId: "<id>",
  entitlementTemplate: {
    "key": "<value>",
    "key1": "<value>",
  },
  invoiceDisplayName: "<value>",
  description: "which planula yet",
  invoiceDisplayGroup: "<value>",
  rateType: "amount",
  supplyScope: "OUTSIDE_SCOPE",
  outsideScopeLabel: "<value>",
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                              | *string*                                                                                                          | :heavy_check_mark:                                                                                                | Unique identifier for a contract line. It stays the same in every version of the contract.                        |
| `itemId`                                                                                                          | *string*                                                                                                          | :heavy_check_mark:                                                                                                | The item the line sells.                                                                                          |
| `billableMetricId`                                                                                                | *string*                                                                                                          | :heavy_check_mark:                                                                                                | The billable metric a metered line bills. Null for a fee line.                                                    |
| `copiedFromPriceId`                                                                                               | *string*                                                                                                          | :heavy_check_mark:                                                                                                | The plan price the line was copied from, for display only. The line does not follow later changes to that price.  |
| `price`                                                                                                           | [models.ContractLinePrice](../models/contractlineprice.md)                                                        | :heavy_check_mark:                                                                                                | How the line is priced: a pricing model and its properties, for example `standard` with `unitPrice`.              |
| `quantity`                                                                                                        | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `billingCadence`                                                                                                  | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `paymentTerm`                                                                                                     | [models.ContractPaymentTerm](../models/contractpaymentterm.md)                                                    | :heavy_check_mark:                                                                                                | `in_advance` charges a period when it starts. `in_arrears` charges it when it ends.                               |
| `billDate`                                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                     | :heavy_check_mark:                                                                                                | The date of the line's one-time charge.                                                                           |
| `startDate`                                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                     | :heavy_check_mark:                                                                                                | The date the line starts billing.                                                                                 |
| `endDate`                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                     | :heavy_check_mark:                                                                                                | The date the line stops billing.                                                                                  |
| `billingAnchor`                                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                     | :heavy_check_mark:                                                                                                | The date the line's billing cycle is counted from.                                                                |
| `invoiceOffsetDays`                                                                                               | *number*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `featureId`                                                                                                       | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `entitlementTemplate`                                                                                             | Record<string, *any*>                                                                                             | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `invoiceDisplayName`                                                                                              | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `description`                                                                                                     | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `invoiceDisplayGroup`                                                                                             | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `rateType`                                                                                                        | [models.ContractRateType](../models/contractratetype.md)                                                          | :heavy_check_mark:                                                                                                | `amount` is a rate in currency. `proportion` is a share of another amount.                                        |
| `supplyScope`                                                                                                     | [models.ContractSupplyScope](../models/contractsupplyscope.md)                                                    | :heavy_check_mark:                                                                                                | Whether the supply is in the scope of tax.                                                                        |
| `outsideScopeLabel`                                                                                               | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `renewal`                                                                                                         | [models.ContractLineRenewal](../models/contractlinerenewal.md)                                                    | :heavy_minus_sign:                                                                                                | Whether the line is copied into the contract's renewal: `include` copies it, `exclude` ends it with the contract. |