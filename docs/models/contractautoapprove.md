# ContractAutoApprove

Two separate choices. `contract`: approve the contract, and each change to it, when it is written. It needs the `contracts:approve` permission. `invoices`: approve its invoices when they are collected.

## Example Usage

```typescript
import { ContractAutoApprove } from "@paygentic/sdk/models";

let value: ContractAutoApprove = {
  contract: false,
  invoices: true,
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `contract`         | *boolean*          | :heavy_check_mark: | N/A                |
| `invoices`         | *boolean*          | :heavy_check_mark: | N/A                |