# ContractDecision

A decision on the version that waits, and the `updatedAt` of the version the person decided on.

## Example Usage

```typescript
import { ContractDecision } from "@paygentic/sdk/models";

let value: ContractDecision = {
  decision: "approve",
  basedOnUpdatedAt: new Date("2026-11-03T04:49:41.530Z"),
};
```

## Fields

| Field                                                                                                                                             | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decision`                                                                                                                                        | [models.ContractDecisionDecision](../models/contractdecisiondecision.md)                                                                          | :heavy_check_mark:                                                                                                                                | `approve` generates the line items and makes the version the one in force. `reject` rejects a draft, or discards a pending change.                |
| `basedOnUpdatedAt`                                                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                     | :heavy_check_mark:                                                                                                                                | The `updatedAt` of the draft or pending change as the person read it. When it changed since, the decision is refused with 409 `CONTRACT_CHANGED`. |
| `reason`                                                                                                                                          | *string*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | Why the version is rejected. An approval refuses it.                                                                                              |
| `text`                                                                                                                                            | *string*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | Notes on the rejection. An approval refuses it.                                                                                                   |