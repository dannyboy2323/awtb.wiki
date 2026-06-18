[**Postcard Stories — API Docs**](../../../../../README.md)

***

[Postcard Stories — API Docs](../../../../../README.md) / [app/api/revalidate/route](../README.md) / POST

# Function: POST()

> **POST**(`req`): `Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>

Defined in: [app/api/revalidate/route.ts:10](https://github.com/dannyboy2323/awtb/blob/ac0af40f6a75297503b471d767d225c6e86f3be1/app/api/revalidate/route.ts#L10)

Receives Sanity publish events and purges the ISR cache.
Protected by HMAC signature validation and rate limiting.

## Parameters

### req

`NextRequest`

## Returns

`Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>
