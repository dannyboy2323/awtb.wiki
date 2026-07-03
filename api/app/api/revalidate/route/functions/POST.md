[**Postcard Stories — API Docs**](../../../../../README.md)

***

[Postcard Stories — API Docs](../../../../../README.md) / [app/api/revalidate/route](../README.md) / POST

# Function: POST()

> **POST**(`req`): `Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>

Defined in: [app/api/revalidate/route.ts:10](https://github.com/dannyboy2323/awtb/blob/b97044079872a04744fc73ddb0924dfd9008f15b/app/api/revalidate/route.ts#L10)

Receives Sanity publish events and purges the ISR cache.
Protected by HMAC signature validation and rate limiting.

## Parameters

### req

`NextRequest`

## Returns

`Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>
