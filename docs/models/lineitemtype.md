# LineItemType

The type of line item. New values may be added, so treat an unrecognised one as a line of an unknown kind rather than failing. 'credit_draw' records the credits a credit price drew from the customer's credit pool and bills no money. 'credit_overage' bills the credits of its credit_draw line that no pool grant could cover. 'discount' and 'adjustment' line items have negative subtotal/total amounts: 'discount' is a grant discount, 'adjustment' is a discount agreed on the subscription.

## Example Usage

```typescript
import { LineItemType } from "@paygentic/sdk/models";

let value: LineItemType = "metered";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"fee" | "metered" | "credit_draw" | "credit_overage" | "manual" | "discount" | "adjustment" | Unrecognized<string>
```