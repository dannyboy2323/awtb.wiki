[**Postcard Stories — API Docs**](../../../../../README.md)

***

[Postcard Stories — API Docs](../../../../../README.md) / [app/api/epub/route](../README.md) / GET

# Function: GET()

> **GET**(`request`): `Promise`\<`Response`\>

Defined in: [app/api/epub/route.ts:50](https://github.com/dannyboy2323/awtb/blob/2681f71edb358fde2a1da7193d38e350c6e4ce01/app/api/epub/route.ts#L50)

Generates an offline EPUB for the requested story or the current featured story.

The optional `slug` query parameter is validated before Sanity is queried. In
browser-test mode, a deterministic fixture exercises the complete download path.

## Parameters

### request

`Request`

## Returns

`Promise`\<`Response`\>
