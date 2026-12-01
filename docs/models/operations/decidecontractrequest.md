# DecideContractRequest

## Example Usage

```typescript
import { DecideContractRequest } from "@paygentic/sdk/models/operations";

let value: DecideContractRequest = {
  id: "<id>",
  contractDecision: {
    decision: "reject",
    basedOnUpdatedAt: new Date("2025-03-31T19:11:15.544Z"),
  },
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `id`                                                        | *string*                                                    | :heavy_check_mark:                                          | The contract ID.                                            |
| `contractDecision`                                          | [models.ContractDecision](../../models/contractdecision.md) | :heavy_check_mark:                                          | N/A                                                         |