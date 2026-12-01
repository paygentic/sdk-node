# ContractRateType

`amount` is a rate in currency. `proportion` is a share of another amount.

## Example Usage

```typescript
import { ContractRateType } from "@paygentic/sdk/models";

let value: ContractRateType = "proportion";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"amount" | "proportion" | Unrecognized<string>
```