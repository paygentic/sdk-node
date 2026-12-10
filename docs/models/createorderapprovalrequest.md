# CreateOrderApprovalRequest

## Example Usage

```typescript
import { CreateOrderApprovalRequest } from "@paygentic/sdk/models";

let value: CreateOrderApprovalRequest = {};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `requester`                                                                                                      | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Deprecated and ignored. The maker is always the authenticated caller; a supplied value never names another user. |
| `note`                                                                                                           | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | N/A                                                                                                              |