# ItemRenewal

Whether a contract line for this item renews with its contract when the line does not say. include renews it, exclude ends it with the contract. When null, a one-off line is excluded and any other line is included.

## Example Usage

```typescript
import { ItemRenewal } from "@paygentic/sdk/models";

let value: ItemRenewal = "exclude";
```

## Values

```typescript
"include" | "exclude"
```