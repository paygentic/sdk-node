# RecordInvoicePaymentResponse

The invoice is settled, or a new payment link exists. The `method` field identifies the shape: `out_of_band` returns the `PAID` invoice; `hosted_link` returns the provider and the new payment link.


## Supported Types

### `models.OutOfBandPaymentResult`

```typescript
const value: models.OutOfBandPaymentResult = {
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

### `models.HostedLinkPaymentResult`

```typescript
const value: models.HostedLinkPaymentResult = {
  method: "hosted_link",
  provider: "airwallex",
  paymentSessionId: "<id>",
  paymentUrl: "https://rectangular-scale.net/",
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

