# ContractExternalReference

The record in another system, such as a CRM deal, that the contract comes from. A create that names a record that already has a contract returns that contract and creates nothing.

## Example Usage

```typescript
import { ContractExternalReference } from "@paygentic/sdk/models";

let value: ContractExternalReference = {
  provider: "<value>",
  externalId: "<id>",
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `provider`                                                                                                                        | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | Lowercase snake_case provider identifier (e.g. `salesforce`, `netsuite`)                                                          |
| `externalId`                                                                                                                      | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | Optional external identifier for cross-referencing with external systems. Alphanumeric characters, hyphens, and underscores only. |