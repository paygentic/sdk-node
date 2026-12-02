# PriceModel

Pricing model of a price as returned by the API. Includes the legacy models ('dynamic', 'percentage') retained for existing prices; 'standard', 'volume' and 'package' can be created (see PriceModelInput).

## Example Usage

```typescript
import { PriceModel } from "@paygentic/sdk/models";

let value: PriceModel = "percentage";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"standard" | "dynamic" | "volume" | "percentage" | "package" | Unrecognized<string>
```