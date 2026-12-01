# OutOfBandPaymentResult

## Example Usage

```typescript
import { OutOfBandPaymentResult } from "@paygentic/sdk/models";

let value: OutOfBandPaymentResult = {
  method: "out_of_band",
  invoice: {
    id: "<id>",
    object: "invoice",
    autoApprove: false,
    billingAnchor: new Date("2024-07-10T23:17:47.301Z"),
    billingCadence: "<value>",
    createdAt: new Date("2026-07-12T01:26:36.944Z"),
    currency: "Mauritius Rupee",
    gracePeriodEnd: new Date("2026-02-14T03:30:30.008Z"),
    grandTotal: "<value>",
    itemCount: 275482,
    merchantId: "<id>",
    paidAmount: "<value>",
    paymentTermDays: 225209,
    periodEnd: new Date("2026-05-18T04:40:23.034Z"),
    periodStart: new Date("2025-05-04T11:52:22.403Z"),
    sequenceNumber: 263044,
    status: "PAYMENT_FAILED",
    customerId: "<id>",
    subtotal: "<value>",
    totalTax: "<value>",
    unpaidAmount: "<value>",
    updatedAt: new Date("2024-01-18T03:31:48.288Z"),
  },
};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `method`                                            | *"out_of_band"*                                     | :heavy_check_mark:                                  | Discriminator: an out-of-band payment was recorded. |
| `invoice`                                           | [models.Invoice](../models/invoice.md)              | :heavy_check_mark:                                  | N/A                                                 |