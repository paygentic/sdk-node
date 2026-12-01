# UpdateItemDetails

## Example Usage

```typescript
import { UpdateItemDetails } from "@paygentic/sdk/models/operations";

let value: UpdateItemDetails = {};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `code`                                                           | *string*                                                         | :heavy_minus_sign:                                               | ITEM_IN_LIVE_CONTRACT when a live contract's line uses the item. |
| `itemId`                                                         | *string*                                                         | :heavy_minus_sign:                                               | N/A                                                              |
| `count`                                                          | *number*                                                         | :heavy_minus_sign:                                               | How many live contracts use the item.                            |
| `contracts`                                                      | [operations.Contract](../../models/operations/contract.md)[]     | :heavy_minus_sign:                                               | Up to five of the live contracts that use the item.              |