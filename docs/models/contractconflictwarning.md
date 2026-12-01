# ContractConflictWarning

A line that shares an item or a billable metric with a line of another live contract of the customer. It never stops an approval.

## Example Usage

```typescript
import { ContractConflictWarning } from "@paygentic/sdk/models";

let value: ContractConflictWarning = {
  code: "ITEM_ON_OTHER_LIVE_CONTRACT",
  lineId: "<id>",
  otherContractId: "<id>",
  otherLineId: "<id>",
  message: "<value>",
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `code`                                                                                     | [models.ContractConflictWarningCode](../models/contractconflictwarningcode.md)             | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `lineId`                                                                                   | *string*                                                                                   | :heavy_check_mark:                                                                         | Unique identifier for a contract line. It stays the same in every version of the contract. |
| `otherContractId`                                                                          | *string*                                                                                   | :heavy_check_mark:                                                                         | Unique identifier for a contract.                                                          |
| `otherLineId`                                                                              | *string*                                                                                   | :heavy_check_mark:                                                                         | Unique identifier for a contract line. It stays the same in every version of the contract. |
| `itemId`                                                                                   | *string*                                                                                   | :heavy_minus_sign:                                                                         | N/A                                                                                        |
| `billableMetricId`                                                                         | *string*                                                                                   | :heavy_minus_sign:                                                                         | N/A                                                                                        |
| `message`                                                                                  | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |