# ContractLineEntitlementBlocker

A line of a contract holds the entitlement.

## Example Usage

```typescript
import { ContractLineEntitlementBlocker } from "@paygentic/sdk/models";

let value: ContractLineEntitlementBlocker = {
  kind: "contractLine",
  contractId: "<id>",
  lineId: "<id>",
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `kind`                                                                                                  | *"contractLine"*                                                                                        | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `contractId`                                                                                            | *string*                                                                                                | :heavy_check_mark:                                                                                      | The contract that holds the blocking line. It is the contract itself when two of its own lines collide. |
| `lineId`                                                                                                | *string*                                                                                                | :heavy_check_mark:                                                                                      | Unique identifier for a contract line. It stays the same in every version of the contract.              |