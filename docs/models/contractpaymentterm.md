# ContractPaymentTerm

`in_advance` charges a period when it starts. `in_arrears` charges it when it ends.

## Example Usage

```typescript
import { ContractPaymentTerm } from "@paygentic/sdk/models";

let value: ContractPaymentTerm = "in_advance";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"in_advance" | "in_arrears" | Unrecognized<string>
```