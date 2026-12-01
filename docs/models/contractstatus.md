# ContractStatus

`draft` and `rejected` hold while the contract was never approved. After approval the status follows the dates, on the customer's clock: `scheduled` before `contractStart`, `active` from it, and `ended` once `contractEnd` or `terminatedAt` has passed.

## Example Usage

```typescript
import { ContractStatus } from "@paygentic/sdk/models";

let value: ContractStatus = "scheduled";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "rejected" | "scheduled" | "active" | "ended" | Unrecognized<string>
```