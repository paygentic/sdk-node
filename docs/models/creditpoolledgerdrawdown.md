# CreditPoolLedgerDrawdown

One price's estimated draw: the usage and the credits it costs.

## Example Usage

```typescript
import { CreditPoolLedgerDrawdown } from "@paygentic/sdk/models";

let value: CreditPoolLedgerDrawdown = {
  price: {
    id: "<id>",
  },
  features: [],
  quantity: 8815.74,
  amount: 6646.32,
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `price`                                                                            | [models.CreditPoolLedgerDrawdownPrice](../models/creditpoolledgerdrawdownprice.md) | :heavy_check_mark:                                                                 | N/A                                                                                |
| `features`                                                                         | [models.CreditPoolLedgerFeature](../models/creditpoolledgerfeature.md)[]           | :heavy_check_mark:                                                                 | Every metered feature of the price, sorted by `key`.                               |
| `quantity`                                                                         | *number*                                                                           | :heavy_check_mark:                                                                 | The metric value of the price's usage in the unsettled periods.                    |
| `amount`                                                                           | *number*                                                                           | :heavy_check_mark:                                                                 | Credits the usage costs, period to date. Positive when credits are drawn.          |