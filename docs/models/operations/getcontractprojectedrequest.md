# GetContractProjectedRequest

## Example Usage

```typescript
import { GetContractProjectedRequest } from "@paygentic/sdk/models/operations";

let value: GetContractProjectedRequest = {
  id: "<id>",
};
```

## Fields

| Field                         | Type                          | Required                      | Description                   |
| ----------------------------- | ----------------------------- | ----------------------------- | ----------------------------- |
| `id`                          | *string*                      | :heavy_check_mark:            | The contract ID.              |
| `limit`                       | *number*                      | :heavy_minus_sign:            | Number of invoices to return. |
| `offset`                      | *number*                      | :heavy_minus_sign:            | Number of invoices to skip.   |