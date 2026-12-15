# ListContractsResponse

Contracts

## Example Usage

```typescript
import { ListContractsResponse } from "@paygentic/sdk/models/operations";

let value: ListContractsResponse = {
  data: [
    {
      id: "<id>",
      object: "contract",
      merchantId: "<id>",
      customerId: "<id>",
      currency: "Somoni",
      status: "rejected",
      createdAt: new Date("2025-11-13T11:18:45.290Z"),
      externalReference: {
        provider: "<value>",
        externalId: "<id>",
      },
      name: "<value>",
      contractStart: new Date("2024-04-11T03:49:57.031Z"),
      contractEnd: new Date("2026-05-20T21:14:44.316Z"),
      billingAnchor: new Date("2025-04-04T07:08:29.573Z"),
      billingStartsAt: new Date("2026-03-08T07:20:41.647Z"),
      upliftPercent: "<value>",
      promptPaymentDiscount: {
        type: "percentage",
        percent: "<value>",
        windowDays: 506839,
      },
      note: "<value>",
      autoCharge: false,
      bankTransferOnly: false,
      autoApprove: {
        contract: false,
        invoices: true,
      },
      terminatedAt: new Date("2026-03-21T16:10:44.851Z"),
      terminationReason: "<value>",
      lines: [
        {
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
          billDate: new Date("2026-05-30T17:21:36.915Z"),
          startDate: new Date("2026-10-07T22:03:53.909Z"),
          endDate: new Date("2025-02-28T14:04:04.297Z"),
          billingAnchor: new Date("2026-11-30T18:45:39.764Z"),
          invoiceOffsetDays: 6681,
          featureId: "<id>",
          entitlementTemplate: {
            "key": "<value>",
            "key1": "<value>",
          },
          invoiceDisplayName: "<value>",
          description: "spirit psst yum",
          invoiceDisplayGroup: "<value>",
          rateType: "proportion",
          supplyScope: "IN_SCOPE",
          outsideScopeLabel: "<value>",
        },
      ],
      updatedAt: new Date("2024-09-15T00:04:58.879Z"),
      createdByPrincipalId: "<id>",
      pendingChange: {
        name: "<value>",
        contractStart: new Date("2026-08-21T19:48:54.376Z"),
        contractEnd: new Date("2026-04-03T13:56:26.821Z"),
        billingAnchor: new Date("2024-09-26T07:25:07.467Z"),
        billingStartsAt: new Date("2026-10-21T23:26:06.614Z"),
        upliftPercent: "<value>",
        promptPaymentDiscount: {
          type: "percentage",
          percent: "<value>",
          windowDays: 506839,
        },
        note: "<value>",
        autoCharge: true,
        bankTransferOnly: false,
        autoApprove: {
          contract: false,
          invoices: true,
        },
        terminatedAt: new Date("2024-02-15T01:44:17.803Z"),
        terminationReason: "<value>",
        lines: [
          {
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
            billDate: new Date("2026-05-30T17:21:36.915Z"),
            startDate: new Date("2026-10-07T22:03:53.909Z"),
            endDate: new Date("2025-02-28T14:04:04.297Z"),
            billingAnchor: new Date("2026-11-30T18:45:39.764Z"),
            invoiceOffsetDays: 6681,
            featureId: "<id>",
            entitlementTemplate: {
              "key": "<value>",
              "key1": "<value>",
            },
            invoiceDisplayName: "<value>",
            description: "spirit psst yum",
            invoiceDisplayGroup: "<value>",
            rateType: "proportion",
            supplyScope: "IN_SCOPE",
            outsideScopeLabel: "<value>",
          },
        ],
        updatedAt: new Date("2025-12-21T13:24:53.736Z"),
        createdByPrincipalId: "<id>",
      },
      decidedAt: new Date("2025-12-28T22:15:17.694Z"),
      decidedByPrincipalId: "<id>",
      rejectReason: "<value>",
      rejectText: null,
    },
  ],
  pagination: {
    limit: 513451,
    offset: 150252,
    total: 898024,
  },
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `data`                                                      | [models.Contract](../../models/contract.md)[]               | :heavy_check_mark:                                          | N/A                                                         |
| `pagination`                                                | [models.OffsetPagination](../../models/offsetpagination.md) | :heavy_check_mark:                                          | Offset-based pagination response.                           |