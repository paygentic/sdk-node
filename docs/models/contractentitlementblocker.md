# ContractEntitlementBlocker

What blocks a line's entitlement: a line of a contract, or an entitlement that no contract line owns.


## Supported Types

### `models.ContractLineEntitlementBlocker`

```typescript
const value: models.ContractLineEntitlementBlocker = {
  kind: "contractLine",
  contractId: "<id>",
  lineId: "<id>",
};
```

### `models.ContractOwnerlessEntitlementBlocker`

```typescript
const value: models.ContractOwnerlessEntitlementBlocker = {
  kind: "entitlement",
  entitlementId: "<id>",
};
```

