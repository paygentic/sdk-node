# ContractPromptPaymentDiscount

A discount for paying early: a percentage off the invoice when the customer pays within a number of days of the invoice's issue. The terms are part of the contract version, so a change to them waits in the pending change until it is approved. Invoices issued after that carry the offer.

## Example Usage

```typescript
import { ContractPromptPaymentDiscount } from "@paygentic/sdk/models";

let value: ContractPromptPaymentDiscount = {
  type: "percentage",
  percent: "<value>",
  windowDays: 732542,
};
```

## Fields

| Field                                                                                                                                        | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                                       | [models.ContractPromptPaymentDiscountType](../models/contractpromptpaymentdiscounttype.md)                                                   | :heavy_check_mark:                                                                                                                           | The kind of discount. Only `percentage` exists.                                                                                              |
| `percent`                                                                                                                                    | *string*                                                                                                                                     | :heavy_check_mark:                                                                                                                           | The discount, in percent, as a decimal string with at most 6 decimal places. It must be greater than 0 and less than 100, for example `2.5`. |
| `windowDays`                                                                                                                                 | *number*                                                                                                                                     | :heavy_check_mark:                                                                                                                           | The number of days after the invoice is issued in which paying takes the discount. At least 1.                                               |