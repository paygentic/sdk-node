# ContractUpdateLine


## Supported Types

### `models.ContractExistingLineEntry`

```typescript
const value: models.ContractExistingLineEntry = {
  id: "<id>",
  quantity: "3",
};
```

### `models.ContractItemLineEntry`

```typescript
const value: models.ContractItemLineEntry = {
  itemId: "<id>",
  price: {
    model: "Jetta",
    properties: {
      "key": "<value>",
      "key1": "<value>",
      "key2": "<value>",
    },
  },
  billingCadence: "<value>",
  paymentTerm: "in_advance",
  quantity: "3",
};
```

### `models.ContractPlanVersionLineEntry`

```typescript
const value: models.ContractPlanVersionLineEntry = {
  planVersionId: "<id>",
};
```

