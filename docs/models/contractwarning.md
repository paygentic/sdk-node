# ContractWarning

A note on the pending change that never stops an approval. `CONTRACT_HAS_RENEWAL`: the contract has a renewal, which copied its lines when it was created and does not take this change; make the change on the renewal too.

## Example Usage

```typescript
import { ContractWarning } from "@paygentic/sdk/models";

let value: ContractWarning = {
  code: "CONTRACT_HAS_RENEWAL",
  renewalContractId: "<id>",
  renewalContractStart: new Date("2024-07-20T22:35:28.065Z"),
  message: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `code`                                                                                        | [models.ContractWarningCode](../models/contractwarningcode.md)                                | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `renewalContractId`                                                                           | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier for a contract.                                                             |
| `renewalContractStart`                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `message`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |