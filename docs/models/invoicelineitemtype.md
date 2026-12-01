# InvoiceLineItemType

The kind of the stored line. New values may be added, so treat an unrecognised one as a line of an unknown kind rather than failing. A `credit_draw` line records the credits a credit price drew from the customer's credit pool and bills no money; a `credit_overage` line bills the credits no pool grant could cover.

## Example Usage

```typescript
import { InvoiceLineItemType } from "@paygentic/sdk/models";

let value: InvoiceLineItemType = "fee";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"fee" | "metered" | "credit_draw" | "credit_overage" | "manual" | "discount" | "adjustment" | Unrecognized<string>
```