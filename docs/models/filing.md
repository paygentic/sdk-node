# Filing

Whether the tax records of the discount are filed with Quaderno: `pending` until filed, `filed` when done, `needs_manual_filing` when Quaderno refused and you file it by hand.

## Example Usage

```typescript
import { Filing } from "@paygentic/sdk/models";

let value: Filing = "filed";
```

## Values

```typescript
"pending" | "filed" | "needs_manual_filing"
```