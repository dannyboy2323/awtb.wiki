[**Postcard Stories — API Docs**](../../../../../README.md)

***

[Postcard Stories — API Docs](../../../../../README.md) / [app/api/revalidate/route](../README.md) / POST

# Function: POST()

> **POST**(`req`): `Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>

Defined in: [app/api/revalidate/route.ts:10](https://github.com/dannyboy2323/awtb/blob/86530b61c5df301c0df0675ff41d912e50f4a6e2/app/api/revalidate/route.ts#L10)

Receives Sanity publish events and purges the ISR cache.
Protected by HMAC signature validation and rate limiting.

## Parameters

### req

`NextRequest`

## Returns

`Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>
