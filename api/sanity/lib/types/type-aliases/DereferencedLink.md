[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/types](../README.md) / DereferencedLink

# Type Alias: DereferencedLink

> **DereferencedLink** = `object`

Defined in: [sanity/lib/types.ts:15](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/types.ts#L15)

Represents a Link after GROQ dereferencing (page becomes a slug string).

The Sanity starter also supported `post` links; that document type has been
removed, so the post linkType and field are gone.

## Properties

### \_type

> **\_type**: `"link"`

Defined in: [sanity/lib/types.ts:16](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/types.ts#L16)

***

### href?

> `optional` **href?**: `string`

Defined in: [sanity/lib/types.ts:18](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/types.ts#L18)

***

### linkType?

> `optional` **linkType?**: `"href"` \| `"page"`

Defined in: [sanity/lib/types.ts:17](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/types.ts#L17)

***

### openInNewTab?

> `optional` **openInNewTab?**: `boolean`

Defined in: [sanity/lib/types.ts:20](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/types.ts#L20)

***

### page?

> `optional` **page?**: `string` \| `null`

Defined in: [sanity/lib/types.ts:19](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/types.ts#L19)
