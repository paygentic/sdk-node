# ContractLinePrice

How the line is priced: a pricing model and its properties, for example `standard` with `unitPrice`.

## Example Usage

```typescript
import { ContractLinePrice } from "@paygentic/sdk/models";

let value: ContractLinePrice = {
  model: "Cruze",
  properties: {
    "key": "<value>",
  },
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `model`                                                                                    | *string*                                                                                   | :heavy_check_mark:                                                                         | The pricing model, for example `standard`.                                                 |
| `properties`                                                                               | Record<string, *any*>                                                                      | :heavy_check_mark:                                                                         | The model's properties. A rate is a decimal string, for example `{ "unitPrice": "1000" }`. |