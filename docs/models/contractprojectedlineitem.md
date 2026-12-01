# ContractProjectedLineItem

A line item of a projected invoice.

## Example Usage

```typescript
import { ContractProjectedLineItem } from "@paygentic/sdk/models";

let value: ContractProjectedLineItem = {
  contractLineId: "<id>",
  contractVersion: 652977,
  itemId: "<id>",
  type: "metered",
  displayName: "Nella94",
  description: "catch hungry apropos",
  periodStart: new Date("2024-10-16T04:13:44.127Z"),
  periodEnd: new Date("2026-02-05T02:56:01.617Z"),
  paymentTerm: "in_advance",
  quantity: "<value>",
  unitPrice: "<value>",
  subtotal: "<value>",
  upliftFactor: "<value>",
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `contractLineId`                                                                                 | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `contractVersion`                                                                                | *number*                                                                                         | :heavy_check_mark:                                                                               | The version of the contract the line item is generated from.                                     |
| `itemId`                                                                                         | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `type`                                                                                           | [models.ContractProjectedLineItemType](../models/contractprojectedlineitemtype.md)               | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `displayName`                                                                                    | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `description`                                                                                    | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `periodStart`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)    | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `periodEnd`                                                                                      | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)    | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `paymentTerm`                                                                                    | [models.ContractProjectedLineItemPaymentTerm](../models/contractprojectedlineitempaymentterm.md) | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `quantity`                                                                                       | *string*                                                                                         | :heavy_check_mark:                                                                               | Null on a metered line until its usage is measured.                                              |
| `unitPrice`                                                                                      | *string*                                                                                         | :heavy_check_mark:                                                                               | The rate, with the uplift applied. Null on usage priced when it closes.                          |
| `subtotal`                                                                                       | *string*                                                                                         | :heavy_check_mark:                                                                               | Null on a metered line until its usage is measured.                                              |
| `upliftFactor`                                                                                   | *string*                                                                                         | :heavy_check_mark:                                                                               | What the line's rate is multiplied by in this window.                                            |