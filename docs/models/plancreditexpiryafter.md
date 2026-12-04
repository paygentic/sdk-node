# PlanCreditExpiryAfter

Each refill's credits expire a fixed time after the refill takes effect.

## Example Usage

```typescript
import { PlanCreditExpiryAfter } from "@paygentic/sdk/models";

let value: PlanCreditExpiryAfter = {
  type: "after",
  duration: "<value>",
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `type`                                                                                                | *"after"*                                                                                             | :heavy_check_mark:                                                                                    | N/A                                                                                                   |
| `duration`                                                                                            | *string*                                                                                              | :heavy_check_mark:                                                                                    | ISO 8601 duration (e.g. 'P1Y') after the refill takes effect. At least one day and at most 100 years. |