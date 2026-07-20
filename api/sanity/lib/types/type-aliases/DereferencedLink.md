[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/types](../README.md) / DereferencedLink

# Type Alias: DereferencedLink

> **DereferencedLink** = `object`

Defined in: [sanity/lib/types.ts:17](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/types.ts#L17)

Represents a Link after GROQ dereferencing (page becomes a slug string).

The Sanity starter also supported `post` links; that document type has been
removed, so the post linkType and field are gone.

## Properties

### \_type

> **\_type**: `"link"`

Defined in: [sanity/lib/types.ts:18](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/types.ts#L18)

***

### href?

> `optional` **href?**: `string`

Defined in: [sanity/lib/types.ts:20](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/types.ts#L20)

***

### linkType?

> `optional` **linkType?**: `"href"` \| `"page"`

Defined in: [sanity/lib/types.ts:19](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/types.ts#L19)

***

### openInNewTab?

> `optional` **openInNewTab?**: `boolean`

Defined in: [sanity/lib/types.ts:22](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/types.ts#L22)

***

### page?

> `optional` **page?**: `string` \| `null`

Defined in: [sanity/lib/types.ts:21](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/types.ts#L21)
