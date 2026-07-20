[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/utils](../README.md) / linkResolver

# Function: linkResolver()

> **linkResolver**(`link`): `string` \| `null`

Defined in: [sanity/lib/utils.ts:36](https://github.com/dannyboy2323/awtb/blob/bc19a9dfa89aa44bd35c69e6265f99a53ffc5e73/sanity/lib/utils.ts#L36)

Resolve a `link` object to a URL path.

Handles the URL and page link types. (The Sanity starter also supported a
`post` link type pointing at `/posts/:slug`; the post document type has been
removed, so that case no longer exists.)

## Parameters

### link

[`DereferencedLink`](../../types/type-aliases/DereferencedLink.md) \| `Link` \| `undefined`

## Returns

`string` \| `null`
