# PlanCreditExpiryEndOfPeriod

Each refill's credits expire when the next refill takes effect. Requires a `recurrencePeriod` on the allocation.

## Example Usage

```typescript
import { PlanCreditExpiryEndOfPeriod } from "@paygentic/sdk/models";

let value: PlanCreditExpiryEndOfPeriod = {
  type: "end_of_period",
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `type`             | *"end_of_period"*  | :heavy_check_mark: | N/A                |