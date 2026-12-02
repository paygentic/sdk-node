# ContractValidationError

One reason the version that waits cannot be approved.

## Example Usage

```typescript
import { ContractValidationError } from "@paygentic/sdk/models";

let value: ContractValidationError = {
  scope: "line",
  code: "<value>",
  message: "<value>",
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `scope`                                                                                                             | [models.ContractValidationErrorScope](../models/contractvalidationerrorscope.md)                                    | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `code`                                                                                                              | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | For example `LINE_ITEM_ARCHIVED`, `LINE_DATES_OUTSIDE_TERM` or `LINE_TERM_END_NOT_ON_WINDOW_BOUNDARY`.              |
| `lineId`                                                                                                            | *string*                                                                                                            | :heavy_minus_sign:                                                                                                  | Unique identifier for a contract line. It stays the same in every version of the contract.                          |
| `field`                                                                                                             | *string*                                                                                                            | :heavy_minus_sign:                                                                                                  | The field to change.                                                                                                |
| `allowedDates`                                                                                                      | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)[]                     | :heavy_minus_sign:                                                                                                  | On `LINE_TERM_END_NOT_ON_WINDOW_BOUNDARY`, the two dates either side of the term end that a window boundary allows. |
| `message`                                                                                                           | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |