# ContractOwnerlessEntitlementBlocker

An entitlement that no contract line owns, such as a subscription's, holds the entitlement.

## Example Usage

```typescript
import { ContractOwnerlessEntitlementBlocker } from "@paygentic/sdk/models";

let value: ContractOwnerlessEntitlementBlocker = {
  kind: "entitlement",
  entitlementId: "<id>",
};
```

## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `kind`                              | *"entitlement"*                     | :heavy_check_mark:                  | N/A                                 |
| `entitlementId`                     | *string*                            | :heavy_check_mark:                  | The id of the blocking entitlement. |