# PriceProperties


## Supported Types

### `models.StandardPriceProperties`

```typescript
const value: models.StandardPriceProperties = {
  unitPrice: "<value>",
};
```

### `models.DynamicPriceProperties`

```typescript
const value: models.DynamicPriceProperties = {
  maxPrice: "<value>",
  minPrice: "<value>",
};
```

### `models.VolumePriceProperties`

```typescript
const value: models.VolumePriceProperties = {
  tiers: [
    {
      upTo: "<value>",
      unitPrice: "<value>",
    },
  ],
};
```

### `models.PackagePriceProperties`

```typescript
const value: models.PackagePriceProperties = {
  blockSize: "<value>",
  blockRate: "<value>",
  window: "billing_period",
};
```

### `models.PercentagePriceProperties`

```typescript
const value: models.PercentagePriceProperties = {
  maxCharge: "<value>",
  minCharge: "<value>",
  percentage: "<value>",
};
```

