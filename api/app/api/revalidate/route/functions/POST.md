[**Postcard Stories — API Docs**](../../../../../README.md)

***

[Postcard Stories — API Docs](../../../../../README.md) / [app/api/revalidate/route](../README.md) / POST

# Function: POST()

> **POST**(`req`): `Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>

Defined in: [app/api/revalidate/route.ts:10](https://github.com/dannyboy2323/awtb/blob/9228856b4390f5222ea97eed7d45699ca612e1e3/app/api/revalidate/route.ts#L10)

Receives Sanity publish events and purges the ISR cache.
Protected by HMAC signature validation and rate limiting.

## Parameters

### req

`NextRequest`

## Returns

`Promise`\<`NextResponse`\<\{ `error`: `string`; \}\> \| `NextResponse`\<\{ `revalidated`: `boolean`; `timestamp`: `string`; `type`: `string`; \}\>\>
