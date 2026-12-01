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
      note: "<value>",
      autoCharge: false,
      bankTransferOnly: false,
      autoApprove: {
        contract: true,
        invoices: true,
      },
      terminatedAt: new Date("2026-08-23T21:49:37.191Z"),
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
          description:
            "through winding airbus spirit psst yum brr scrutinise ah",
          invoiceDisplayGroup: "<value>",
          rateType: "proportion",
          supplyScope: "OUTSIDE_SCOPE",
          outsideScopeLabel: "<value>",
        },
      ],
      updatedAt: new Date("2026-07-04T14:07:50.771Z"),
      createdByPrincipalId: "<id>",
      pendingChange: {
        name: "<value>",
        contractStart: new Date("2026-07-20T13:34:27.081Z"),
        contractEnd: new Date("2026-08-24T06:30:53.969Z"),
        billingAnchor: new Date("2026-08-19T22:11:36.970Z"),
        billingStartsAt: new Date("2026-11-14T00:42:01.799Z"),
        upliftPercent: "<value>",
        note: "<value>",
        autoCharge: false,
        bankTransferOnly: false,
        autoApprove: {
          contract: true,
          invoices: true,
        },
        terminatedAt: new Date("2026-11-23T17:24:57.448Z"),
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
            description:
              "through winding airbus spirit psst yum brr scrutinise ah",
            invoiceDisplayGroup: "<value>",
            rateType: "proportion",
            supplyScope: "OUTSIDE_SCOPE",
            outsideScopeLabel: "<value>",
          },
        ],
        updatedAt: new Date("2026-11-10T02:13:26.586Z"),
        createdByPrincipalId: null,
      },
      decidedAt: new Date("2024-09-11T04:07:39.596Z"),
      decidedByPrincipalId: "<id>",
      rejectReason: "<value>",
      rejectText: "<value>",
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