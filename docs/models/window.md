# Window

The span over which usage is rounded up to whole blocks. Only 'billing_period' is supported: usage is totalled over each billed period of the price and rounded up once. A package price must set pricingUnitId, and cannot set grantDiscountEnabled or invoiceDisplayGroup.

## Example Usage

```typescript
import { Window } from "@paygentic/sdk/models";

let value: Window = "billing_period";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"billing_period" | Unrecognized<string>
```