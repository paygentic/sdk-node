# Contracts

## Overview

A `Contract` is a set of priced lines with a fixed term, owned by one customer and billed in one currency. Every contract, and every change to it, is approved before it bills.

### Available Operations

* [createContract](#createcontract) - Create
* [listContracts](#listcontracts) - List
* [getContract](#getcontract) - Get
* [updateContract](#updatecontract) - Update
* [decideContract](#decidecontract) - Approve or reject
* [getContractProjected](#getcontractprojected) - Projected invoices

## createContract

Creates a contract as a draft for a customer of your merchant. Nothing is billed until the contract is approved. Both `autoApprove` values are required, with no default. A customer, item, billable metric or plan version of another merchant answers 404, and nothing is written.

With an `externalReference`, a create finds the contract that record already has. When there is one, the response is that contract, with status 200, and nothing is created. A rejected contract does not count: the record's next create makes a new contract. Sends of one record are handled one at a time. When two sends arrive together and the second waits too long for the first, it answers 409 `TRANSIENT_CONTENTION`: that is not a completed send, so send it again. A new contract answers 201.

With an `idempotencyKey`, a repeat of the request answers 200 with the contract the first send made, whatever its status: send the same key when an answer was lost, and you never make a second contract. The key is checked before the `externalReference`. Sends of one key are handled one at a time; one that waits too long answers 409 `TRANSIENT_CONTENTION`, which is not a completed send, so send it again with the same key.

A `currency` the platform does not support answers 400 `CONTRACT_CURRENCY_NOT_SUPPORTED` naming it, and nothing is written. A supported `currency` your merchant has not enabled yet answers 201 with a draft, and `validation` holds a `CONTRACT_CURRENCY_NOT_ENABLED` entry on the field `currency`: the draft cannot be approved until you enable the currency.

With `autoApprove.contract: true`, the create needs the `contracts:approve` permission and answers 403 without it. A valid contract is then approved in the same request. When it is not valid, the contract stays a draft and `validation` lists the errors.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createContract" method="post" path="/v0/contracts" -->
```typescript
import { Paygentic } from "@paygentic/sdk";

const paygentic = new Paygentic({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await paygentic.contracts.createContract({
    customerId: "<id>",
    currency: "Baht",
    name: "<value>",
    contractStart: new Date("2024-08-09T00:47:00.696Z"),
    contractEnd: new Date("2026-08-18T07:23:51.135Z"),
    autoCharge: false,
    bankTransferOnly: false,
    autoApprove: {
      contract: false,
      invoices: true,
    },
    lines: [],
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { PaygenticCore } from "@paygentic/sdk/core.js";
import { contractsCreateContract } from "@paygentic/sdk/funcs/contractsCreateContract.js";

// Use `PaygenticCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const paygentic = new PaygenticCore({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await contractsCreateContract(paygentic, {
    customerId: "<id>",
    currency: "Baht",
    name: "<value>",
    contractStart: new Date("2024-08-09T00:47:00.696Z"),
    contractEnd: new Date("2026-08-18T07:23:51.135Z"),
    autoCharge: false,
    bankTransferOnly: false,
    autoApprove: {
      contract: false,
      invoices: true,
    },
    lines: [],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contractsCreateContract failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [models.ContractCreate](../../models/contractcreate.md)                                                                                                                        | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.Contract](../../models/contract.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorT                | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.ErrorT                | 401, 403, 404, 409           | application/json             |
| errors.ErrorT                | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## listContracts

Lists the contracts of the merchants you can read, newest first. Pass `merchantId` to list one merchant's contracts: a `merchantId` you cannot read answers 403, not an empty page. Filter by `customerId`, by `status` and by `hasPendingChange`: `true` returns the drafts never approved and the approved contracts with a change that waits for a decision.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listContracts" method="get" path="/v0/contracts" -->
```typescript
import { Paygentic } from "@paygentic/sdk";

const paygentic = new Paygentic({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await paygentic.contracts.listContracts({});

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { PaygenticCore } from "@paygentic/sdk/core.js";
import { contractsListContracts } from "@paygentic/sdk/funcs/contractsListContracts.js";

// Use `PaygenticCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const paygentic = new PaygenticCore({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await contractsListContracts(paygentic, {});
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contractsListContracts failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListContractsRequest](../../models/operations/listcontractsrequest.md)                                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.ListContractsResponse](../../models/operations/listcontractsresponse.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorT                | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.ErrorT                | 401, 403                     | application/json             |
| errors.ErrorT                | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## getContract

Returns the contract in force with its lines: the last approved version, or the draft while nothing is approved yet. When a change waits for approval, `pendingChange` holds it in the same shape, with its own `updatedAt`. A contract of another merchant answers 404, as an unknown one does.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getContract" method="get" path="/v0/contracts/{id}" -->
```typescript
import { Paygentic } from "@paygentic/sdk";

const paygentic = new Paygentic({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await paygentic.contracts.getContract({
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { PaygenticCore } from "@paygentic/sdk/core.js";
import { contractsGetContract } from "@paygentic/sdk/funcs/contractsGetContract.js";

// Use `PaygenticCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const paygentic = new PaygenticCore({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await contractsGetContract(paygentic, {
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contractsGetContract failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetContractRequest](../../models/operations/getcontractrequest.md)                                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.Contract](../../models/contract.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorT                | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.ErrorT                | 401, 403, 404                | application/json             |
| errors.ErrorT                | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## updateContract

Edits the draft while the contract was never approved. Once it is approved, the first PATCH opens a pending change as a copy of the version in force with the fields sent applied, and later PATCHes edit that change. The version in force does not change until the pending change is approved.

Send `basedOnUpdatedAt` with the `updatedAt` you read, to edit a draft or a pending change. Without it, a contract that has one answers 409 `CONTRACT_PENDING_CHANGE_EXISTS`. A draft that changed since you read it answers 409 `CONTRACT_CHANGED`. A rejected contract answers 409 `CONTRACT_NOT_PENDING`. With `autoApprove.contract: true`, a change whose end runs past the start of the contract's renewal answers 409 `CONTRACT_RENEWED`, naming the renewal in `details.renewedBy`, and nothing is written.

When you send `lines`, they are the complete set. A line you leave out is removed. Without `lines`, the lines stay as they are. A line you keep cannot change its item: an entry with another of your items as `itemId` is refused with 400 `CONTRACT_LINE_ITEM_CHANGED` (an item that is not yours is 404). To sell another item, leave the line out and add a new item entry with `replacesLineId` naming it, so the new line bills from the old line's next billing moment. A one-off line whose charge is already on an invoice past draft cannot give way to a one-off for another item: that would bill the charge again, so the PATCH answers 400 `CONTRACT_LINE_ONE_OFF_BILLED` on the new entry and writes nothing. While the charge is not billed, the one-off can be removed and another added. The customer and the currency cannot change: send the same value or leave them out, else the response is 400 `CONTRACT_FIELD_FIXED`.

When the draft or the pending change, with this PATCH applied, has `autoApprove.contract: true`, the PATCH needs the `contracts:approve` permission and answers 403 without it. This is so even when the body does not send `autoApprove`, for example a rename of a contract that already auto-approves. Such a PATCH approves a draft in the same request when its content is valid. When it is not valid, the draft stays waiting and `validation` lists the errors. A pending change to an approved contract is approved the same way, and its terms apply from each line's next billing moment. When an invoice of the contract is being calculated, the PATCH answers 409 `CONTRACT_INVOICE_CALCULATING` and writes nothing; retry it in a moment.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updateContract" method="patch" path="/v0/contracts/{id}" -->
```typescript
import { Paygentic } from "@paygentic/sdk";

const paygentic = new Paygentic({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await paygentic.contracts.updateContract({
    id: "<id>",
    contractUpdate: {
      lines: [
        {
          id: "<id>",
          quantity: "3",
        },
      ],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { PaygenticCore } from "@paygentic/sdk/core.js";
import { contractsUpdateContract } from "@paygentic/sdk/funcs/contractsUpdateContract.js";

// Use `PaygenticCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const paygentic = new PaygenticCore({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await contractsUpdateContract(paygentic, {
    id: "<id>",
    contractUpdate: {
      lines: [
        {
          id: "<id>",
          quantity: "3",
        },
      ],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contractsUpdateContract failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdateContractRequest](../../models/operations/updatecontractrequest.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.Contract](../../models/contract.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorT                | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.ErrorT                | 401, 403, 404, 409           | application/json             |
| errors.ErrorT                | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## decideContract

Approves or rejects the draft of a contract that was never approved, or the change that waits beside an approved contract. Needs the `contracts:approve` permission, whoever wrote the contract. Send the `updatedAt` of the version you read as `basedOnUpdatedAt`.

`approve` writes every line item of the whole term in one transaction, and the contract becomes the version in force with the approver and the time recorded. The approval time is read from the customer's test clock when it has one. Approving a change to a contract that is already approved writes every line again from its first window not yet billed: line items on a `CLOSING` or `CLOSED` invoice come off it, and line items on an invoice past `DRAFT` do not change. A `DRAFT` invoice that the change would bill differently is cancelled, and all its lines go back to be invoiced again with the changed ones on the next collection; a `DRAFT` the change bills the same is left as it is. It answers 409 `CONTRACT_INVOICE_CALCULATING` and changes nothing when a line item it would change is on an invoice being calculated; retry the approval a moment later. `reject` ends a draft as `rejected`, or discards a pending change and leaves the version in force as it was.

409 carries a `code`. `CONTRACT_NOT_PENDING`: nothing waits for a decision, because the contract was decided or rejected. `CONTRACT_CHANGED`: the version changed after you read it. `CONTRACT_INVALID`: the content has validation errors, listed in `details.errors`. `CONTRACT_RENEWED`: the contract has a renewal, named in `details.renewedBy`, and the change's end (`contractEnd`, or an earlier `terminatedAt`) runs past the renewal's start; reject the renewal, or terminate it at its start, first. Each 409 leaves the contract as it was.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="decideContract" method="post" path="/v0/contracts/{id}/decision" -->
```typescript
import { Paygentic } from "@paygentic/sdk";

const paygentic = new Paygentic({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await paygentic.contracts.decideContract({
    id: "<id>",
    contractDecision: {
      decision: "reject",
      basedOnUpdatedAt: new Date("2025-04-08T08:14:55.793Z"),
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { PaygenticCore } from "@paygentic/sdk/core.js";
import { contractsDecideContract } from "@paygentic/sdk/funcs/contractsDecideContract.js";

// Use `PaygenticCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const paygentic = new PaygenticCore({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await contractsDecideContract(paygentic, {
    id: "<id>",
    contractDecision: {
      decision: "reject",
      basedOnUpdatedAt: new Date("2025-04-08T08:14:55.793Z"),
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contractsDecideContract failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.DecideContractRequest](../../models/operations/decidecontractrequest.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.Contract](../../models/contract.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorT                | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.ErrorT                | 401, 403, 404, 409           | application/json             |
| errors.ErrorT                | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |

## getContractProjected

Returns the invoices the contract would produce, grouped as the invoice collector groups them, and writes nothing. It reads the pending change when one waits for approval and the contract in force otherwise. From a line's next billing moment a pending change shows its new amounts; before it, the amounts of the contract in force. A window already on an invoice, whatever its status, is not listed: the contract's invoices show it. When approving the pending change would take a window off its invoice (a draft, or an invoice not yet a draft), its replacement is listed, and so is every other fee or usage window of the contract on a draft that approval cancels. An invoice is one customer, currency, `autoCharge`, `bankTransferOnly`, `autoApprove.invoices`, invoice date and charge date, so a renewal invoiced early is apart from usage charged on the same day. The dates read on the customer's clock: an invoice date that has passed is shown as now. A metered line shows its rate in `unitPrice` and has no `quantity` or `subtotal` until the usage is measured. `paymentTermDays` is the larger of the customer's term (else the merchant's) and the days from the invoice date to the charge date. A rejected contract has no invoices. A draft with content no invoice can be generated from answers 400 `CONTRACT_LINE_NOT_PROJECTABLE`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getContractProjected" method="get" path="/v0/contracts/{id}/projected" -->
```typescript
import { Paygentic } from "@paygentic/sdk";

const paygentic = new Paygentic({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await paygentic.contracts.getContractProjected({
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { PaygenticCore } from "@paygentic/sdk/core.js";
import { contractsGetContractProjected } from "@paygentic/sdk/funcs/contractsGetContractProjected.js";

// Use `PaygenticCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const paygentic = new PaygenticCore({
  bearerAuth: process.env["PAYGENTIC_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await contractsGetContractProjected(paygentic, {
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("contractsGetContractProjected failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetContractProjectedRequest](../../models/operations/getcontractprojectedrequest.md)                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetContractProjectedResponse](../../models/operations/getcontractprojectedresponse.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorT                | 400                          | application/json             |
| errors.ValidationError       | 400                          | application/json             |
| errors.ErrorT                | 401, 403, 404                | application/json             |
| errors.ErrorT                | 500                          | application/json             |
| errors.PaygenticDefaultError | 4XX, 5XX                     | \*/\*                        |