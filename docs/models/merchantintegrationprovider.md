# MerchantIntegrationProvider

External provider a merchant can connect at the tenant level. `netsuite`, `accountsiq` and `xero` are returned on reads wherever a connection exists, but connecting them is accepted only in local and development environments; elsewhere the connect request is refused with 404. `xero` is connected and disconnected only through the Xero sign-in: this API refuses it with 409 (`XERO_SIGN_IN_ONLY`).

## Example Usage

```typescript
import { MerchantIntegrationProvider } from "@paygentic/sdk/models";

let value: MerchantIntegrationProvider = "salesforce";
```

## Values

```typescript
"salesforce" | "netsuite" | "accountsiq" | "xero"
```