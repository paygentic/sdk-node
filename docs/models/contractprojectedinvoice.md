# ContractProjectedInvoice

An invoice the contract would produce. It does not exist yet.

## Example Usage

```typescript
import { ContractProjectedInvoice } from "@paygentic/sdk/models";

let value: ContractProjectedInvoice = {
  invoiceAt: new Date("2026-06-17T00:00:03.175Z"),
  chargeDate: new Date("2026-12-12T10:03:35.825Z"),
  dueAt: new Date("2026-12-14T20:27:52.190Z"),
  paymentTermDays: 157163,
  currency: "Bahamian Dollar",
  autoCharge: true,
  bankTransferOnly: false,
  autoApproveInvoices: false,
  lineItems: [],
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `invoiceAt`                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | When the invoice is raised.                                                                                    |
| `chargeDate`                                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | When every line item on the invoice is due, before the payment term.                                           |
| `dueAt`                                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | The invoice date plus `paymentTermDays`, at the start of a UTC day.                                            |
| `paymentTermDays`                                                                                              | *number*                                                                                                       | :heavy_check_mark:                                                                                             | The larger of the customer's term, else the merchant's, and the days from the invoice date to the charge date. |
| `currency`                                                                                                     | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `autoCharge`                                                                                                   | *boolean*                                                                                                      | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `bankTransferOnly`                                                                                             | *boolean*                                                                                                      | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `autoApproveInvoices`                                                                                          | *boolean*                                                                                                      | :heavy_check_mark:                                                                                             | Whether the invoice skips DRAFT: the contract's `autoApprove.invoices`.                                        |
| `lineItems`                                                                                                    | [models.ContractProjectedLineItem](../models/contractprojectedlineitem.md)[]                                   | :heavy_check_mark:                                                                                             | N/A                                                                                                            |