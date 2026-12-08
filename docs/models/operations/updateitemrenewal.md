# UpdateItemRenewal

Whether a contract line for this item renews with its contract when the line does not say. include renews it, exclude ends it with the contract. When null, a one-off line is excluded and any other line is included. Send null to clear it.

## Example Usage

```typescript
import { UpdateItemRenewal } from "@paygentic/sdk/models/operations";

let value: UpdateItemRenewal = "exclude";
```

## Values

```typescript
"include" | "exclude"
```