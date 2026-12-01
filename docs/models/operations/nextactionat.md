# NextActionAt

Filter for invoices ready for processing (platform only). Lists subscription invoices only: invoices that belong to a customer are not processed this way yet.

## Example Usage

```typescript
import { NextActionAt } from "@paygentic/sdk/models/operations";

let value: NextActionAt = "ready";
```

## Values

```typescript
"ready"
```