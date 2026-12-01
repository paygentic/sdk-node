# LineItemSourceType

`subscription` for a line of a subscription, `contract` for a line generated from a contract, `manual` for a manual line on a contract line or on a customer alone. More values may be added.

## Example Usage

```typescript
import { LineItemSourceType } from "@paygentic/sdk/models";

let value: LineItemSourceType = "subscription";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"subscription" | "contract" | "manual" | Unrecognized<string>
```