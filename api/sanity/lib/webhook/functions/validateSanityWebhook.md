[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/webhook](../README.md) / validateSanityWebhook

# Function: validateSanityWebhook()

> **validateSanityWebhook**(`req`): `Promise`\<\{ `_type`: `string`; \} \| `null`\>

Defined in: [sanity/lib/webhook.ts:8](https://github.com/dannyboy2323/awtb/blob/44a94e6eed4e7883ed92f7b6043b65b38934d4bb/sanity/lib/webhook.ts#L8)

Validates an incoming Sanity webhook request using HMAC signature.
Throws if the signature is invalid — never trust unvalidated webhooks.

## Parameters

### req

`NextRequest`

## Returns

`Promise`\<\{ `_type`: `string`; \} \| `null`\>
