# CreditPoolLedgerFeature

A metered feature of a price.

## Example Usage

```typescript
import { CreditPoolLedgerFeature } from "@paygentic/sdk/models";

let value: CreditPoolLedgerFeature = {
  id: "<id>",
  key: "<key>",
  name: "<value>",
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `id`               | *string*           | :heavy_check_mark: | The feature id.    |
| `key`              | *string*           | :heavy_check_mark: | The feature key.   |
| `name`             | *string*           | :heavy_check_mark: | The feature name.  |