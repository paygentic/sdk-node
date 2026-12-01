# UpdateContractRequest

## Example Usage

```typescript
import { UpdateContractRequest } from "@paygentic/sdk/models/operations";

let value: UpdateContractRequest = {
  id: "<id>",
  contractUpdate: {
    lines: [
      {
        id: "<id>",
        quantity: "3",
      },
    ],
  },
};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `id`                                                    | *string*                                                | :heavy_check_mark:                                      | The contract ID.                                        |
| `contractUpdate`                                        | [models.ContractUpdate](../../models/contractupdate.md) | :heavy_check_mark:                                      | N/A                                                     |