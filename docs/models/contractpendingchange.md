# ContractPendingChange

A change to an approved contract that waits for a decision. It has the same fields as the contract, with the values the change would give.

## Example Usage

```typescript
import { ContractPendingChange } from "@paygentic/sdk/models";

let value: ContractPendingChange = {
  name: "<value>",
  contractStart: new Date("2026-03-21T11:07:40.596Z"),
  contractEnd: new Date("2024-07-02T05:57:19.200Z"),
  billingAnchor: new Date("2024-08-12T15:05:23.846Z"),
  billingStartsAt: new Date("2025-08-21T20:30:57.924Z"),
  upliftPercent: "<value>",
  note: "<value>",
  autoCharge: false,
  bankTransferOnly: true,
  autoApprove: {
    contract: true,
    invoices: true,
  },
  terminatedAt: new Date("2025-11-29T08:28:53.140Z"),
  terminationReason: "<value>",
  lines: [
    {
      id: "<id>",
      itemId: "<id>",
      billableMetricId: "<id>",
      copiedFromPriceId: "<id>",
      price: {
        model: "CTS",
        properties: {
          "key": "<value>",
          "key1": "<value>",
        },
      },
      quantity: "<value>",
      billingCadence: "<value>",
      paymentTerm: "in_arrears",
      billDate: new Date("2026-01-26T06:16:38.499Z"),
      startDate: new Date("2025-12-23T15:25:49.965Z"),
      endDate: new Date("2024-07-11T17:24:44.444Z"),
      billingAnchor: new Date("2026-03-28T13:37:01.201Z"),
      invoiceOffsetDays: 669506,
      featureId: "<id>",
      entitlementTemplate: null,
      invoiceDisplayName: "<value>",
      description: "through winding airbus spirit psst yum brr scrutinise ah",
      invoiceDisplayGroup: "<value>",
      rateType: "proportion",
      supplyScope: "OUTSIDE_SCOPE",
      outsideScopeLabel: "<value>",
    },
  ],
  updatedAt: new Date("2025-11-07T03:40:21.167Z"),
  createdByPrincipalId: "<id>",
};
```

## Fields

| Field                                                                                                                                                                                                     | Type                                                                                                                                                                                                      | Required                                                                                                                                                                                                  | Description                                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                                                                                                                    | *string*                                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `contractStart`                                                                                                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                             | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `contractEnd`                                                                                                                                                                                             | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                             | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `billingAnchor`                                                                                                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                             | :heavy_check_mark:                                                                                                                                                                                        | The date the contract's billing cycles are counted from.                                                                                                                                                  |
| `billingStartsAt`                                                                                                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                             | :heavy_check_mark:                                                                                                                                                                                        | The date billing starts, when it is not the contract start.                                                                                                                                               |
| `upliftPercent`                                                                                                                                                                                           | *string*                                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                        | The yearly price uplift, in percent.                                                                                                                                                                      |
| `note`                                                                                                                                                                                                    | *string*                                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `autoCharge`                                                                                                                                                                                              | *boolean*                                                                                                                                                                                                 | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `bankTransferOnly`                                                                                                                                                                                        | *boolean*                                                                                                                                                                                                 | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `autoApprove`                                                                                                                                                                                             | [models.ContractAutoApprove](../models/contractautoapprove.md)                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                        | Two separate choices. `contract`: approve the contract, and each change to it, when it is written. It needs the `contracts:approve` permission. `invoices`: approve its invoices when they are collected. |
| `terminatedAt`                                                                                                                                                                                            | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                             | :heavy_check_mark:                                                                                                                                                                                        | The date the contract was ended early.                                                                                                                                                                    |
| `terminationReason`                                                                                                                                                                                       | *string*                                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `lines`                                                                                                                                                                                                   | [models.ContractLine](../models/contractline.md)[]                                                                                                                                                        | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |
| `updatedAt`                                                                                                                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                             | :heavy_check_mark:                                                                                                                                                                                        | When this version last changed. Send it back as `basedOnUpdatedAt` to edit it.                                                                                                                            |
| `createdByPrincipalId`                                                                                                                                                                                    | *string*                                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |