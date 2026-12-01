# GetContractProjectedResponse

The projected invoices, earliest first

## Example Usage

```typescript
import { GetContractProjectedResponse } from "@paygentic/sdk/models/operations";

let value: GetContractProjectedResponse = {
  data: [],
  pagination: {
    limit: 513451,
    offset: 150252,
    total: 898024,
  },
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `data`                                                                        | [models.ContractProjectedInvoice](../../models/contractprojectedinvoice.md)[] | :heavy_check_mark:                                                            | N/A                                                                           |
| `pagination`                                                                  | [models.OffsetPagination](../../models/offsetpagination.md)                   | :heavy_check_mark:                                                            | Offset-based pagination response.                                             |