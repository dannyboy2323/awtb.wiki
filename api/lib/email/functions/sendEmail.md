[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/email](../README.md) / sendEmail

# Function: sendEmail()

> **sendEmail**(`options`): `Promise`\<`CreateEmailResponseSuccess`\>

Defined in: [lib/email.ts:43](https://github.com/dannyboy2323/awtb/blob/e2e61bc66b15892ae0d8733f6f9b142b19c3ec13/lib/email.ts#L43)

Sends a transactional email via Resend.
Throws on failure — wrap in try/catch in API routes.

## Parameters

### options

[`SendEmailOptions`](../interfaces/SendEmailOptions.md)

## Returns

`Promise`\<`CreateEmailResponseSuccess`\>
