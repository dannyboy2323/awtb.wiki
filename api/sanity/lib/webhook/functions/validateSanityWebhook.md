[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/webhook](../README.md) / validateSanityWebhook

# Function: validateSanityWebhook()

> **validateSanityWebhook**(`req`): `Promise`\<\{ `_type`: `string`; \} \| `null`\>

Defined in: [sanity/lib/webhook.ts:8](https://github.com/dannyboy2323/awtb/blob/806cdd5202855f8a9981fda3c8a854dec7fec467/sanity/lib/webhook.ts#L8)

Validates an incoming Sanity webhook request using HMAC signature.
Throws if the signature is invalid — never trust unvalidated webhooks.

## Parameters

### req

`NextRequest`

## Returns

`Promise`\<\{ `_type`: `string`; \} \| `null`\>
