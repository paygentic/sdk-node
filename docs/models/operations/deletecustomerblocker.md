# DeleteCustomerBlocker

## Example Usage

```typescript
import { DeleteCustomerBlocker } from "@paygentic/sdk/models/operations";

let value: DeleteCustomerBlocker = {
  type: "subscriptionProposals",
  count: 948917,
  items: [
    {},
  ],
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `type`                                                                           | [operations.DeleteCustomerType](../../models/operations/deletecustomertype.md)   | :heavy_check_mark:                                                               | N/A                                                                              |
| `count`                                                                          | *number*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |
| `items`                                                                          | [operations.DeleteCustomerItem](../../models/operations/deletecustomeritem.md)[] | :heavy_check_mark:                                                               | N/A                                                                              |