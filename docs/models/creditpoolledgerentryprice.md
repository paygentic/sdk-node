# CreditPoolLedgerEntryPrice

The credit price the credits were drawn through. Set on a `decrement` and on a reversal; null on every other entry.

## Example Usage

```typescript
import { CreditPoolLedgerEntryPrice } from "@paygentic/sdk/models";

let value: CreditPoolLedgerEntryPrice = {
  id: "<id>",
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `id`               | *string*           | :heavy_check_mark: | The price id.      |