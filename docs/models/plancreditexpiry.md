# PlanCreditExpiry

When each refill's credits expire. Optional on write and always returned on read; an allocation stored without one reads as `never`. `end_of_period` is accepted only with a `recurrencePeriod`.


## Supported Types

### `models.PlanCreditExpiryNever`

```typescript
const value: models.PlanCreditExpiryNever = {
  type: "never",
};
```

### `models.PlanCreditExpiryEndOfPeriod`

```typescript
const value: models.PlanCreditExpiryEndOfPeriod = {
  type: "end_of_period",
};
```

### `models.PlanCreditExpiryAfter`

```typescript
const value: models.PlanCreditExpiryAfter = {
  type: "after",
  duration: "<value>",
};
```

