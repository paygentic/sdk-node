# InvoicePaymentLinkErrorCode

Why Paygentic cannot create a payment link for the invoice.

## Example Usage

```typescript
import { InvoicePaymentLinkErrorCode } from "@paygentic/sdk/models";

let value: InvoicePaymentLinkErrorCode = "INVOICE_BANK_TRANSFER_ONLY";
```

## Values

```typescript
"INVOICE_NOT_LINKABLE_STATUS" | "INVOICE_NO_BALANCE" | "MERCHANT_NO_PAYMENT_ACCOUNT" | "INVOICE_BANK_TRANSFER_ONLY"
```