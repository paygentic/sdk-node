# CreateItemRenewal

Whether a contract line for this item renews with its contract when the line does not say. include renews it, exclude ends it with the contract. When null, a one-off line is excluded and any other line is included.

## Example Usage

```typescript
import { CreateItemRenewal } from "@paygentic/sdk/models/operations";

let value: CreateItemRenewal = "include";
```

## Values

```typescript
"include" | "exclude"
```