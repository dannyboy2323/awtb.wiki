[**Postcard Stories — API Docs**](../../../../../README.md)

***

[Postcard Stories — API Docs](../../../../../README.md) / [app/api/epub/route](../README.md) / GET

# Function: GET()

> **GET**(`request`): `Promise`\<`Response`\>

Defined in: [app/api/epub/route.ts:50](https://github.com/dannyboy2323/awtb/blob/477b41dafa7c042fb86c5f265bfb3a3ca0dd5ae3/app/api/epub/route.ts#L50)

Generates an offline EPUB for the requested story or the current featured story.

The optional `slug` query parameter is validated before Sanity is queried. In
browser-test mode, a deterministic fixture exercises the complete download path.

## Parameters

### request

`Request`

## Returns

`Promise`\<`Response`\>
