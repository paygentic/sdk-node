# CreditPoolBalance

What a pool holds as of `asOf`, in credits. `committed` is funding minus the credits drawn by issued invoices and the credits of grants that ended. `estimate` is the cost to date of the periods not yet issued. `balance` is `committed` minus `estimate` minus what ended grants would still lose to those periods: what the pool can still fund.

## Example Usage

```typescript
import { CreditPoolBalance } from "@paygentic/sdk/models";

let value: CreditPoolBalance = {
  asOf: new Date("2026-09-06T19:13:24.910Z"),
  committed: 6795.11,
  estimate: 2441.39,
  balance: 865.3,
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `asOf`                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)        | :heavy_check_mark:                                                                                   | The instant the balance was read: the pool's test clock when its subscriptions run on one, else now. |
| `committed`                                                                                          | *number*                                                                                             | :heavy_check_mark:                                                                                   | Credits left after every issued draw.                                                                |
| `estimate`                                                                                           | *number*                                                                                             | :heavy_check_mark:                                                                                   | Credits the unissued periods have used so far.                                                       |
| `balance`                                                                                            | *number*                                                                                             | :heavy_check_mark:                                                                                   | What the pool can still fund. It is negative when usage outruns the pool.                            |