# ContractPlanVersionLineEntry

One new line for each price of the plan version. A line copies the price's model, rate, cadence, payment term, display fields and entitlement template, and does not follow later changes to the plan.

## Example Usage

```typescript
import { ContractPlanVersionLineEntry } from "@paygentic/sdk/models";

let value: ContractPlanVersionLineEntry = {
  planVersionId: "<id>",
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `planVersionId`                                            | *string*                                                   | :heavy_check_mark:                                         | The plan version to copy. It must belong to your merchant. |