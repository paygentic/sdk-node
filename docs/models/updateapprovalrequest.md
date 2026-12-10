# UpdateApprovalRequest

## Example Usage

```typescript
import { UpdateApprovalRequest } from "@paygentic/sdk/models";

let value: UpdateApprovalRequest = {
  decision: "cancelled",
};
```

## Fields

| Field                                                                                                                                              | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decision`                                                                                                                                         | [models.UpdateApprovalRequestDecision](../models/updateapprovalrequestdecision.md)                                                                 | :heavy_check_mark:                                                                                                                                 | approved/rejected: reviewer decision (maker-checker enforced). cancelled: recall a pending approval or reopen an approved one.                     |
| `note`                                                                                                                                             | *string*                                                                                                                                           | :heavy_minus_sign:                                                                                                                                 | N/A                                                                                                                                                |
| `actorId`                                                                                                                                          | *string*                                                                                                                                           | :heavy_minus_sign:                                                                                                                                 | Deprecated and ignored. The reviewer, or the requester of a cancel, is always the authenticated caller; a supplied value never names another user. |