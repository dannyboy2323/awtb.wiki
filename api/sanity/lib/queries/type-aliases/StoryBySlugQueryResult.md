[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / StoryBySlugQueryResult

# Type Alias: StoryBySlugQueryResult

> **StoryBySlugQueryResult** = \{ `_id`: `string`; `body`: `unknown`[] \| `null`; `coverImage`: \{ `alt`: `string` \| `null`; `asset`: \{ `_id`: `string`; `metadata`: \{ `dimensions`: \{ `height`: `number`; `width`: `number`; \}; \} \| `null`; `url`: `string`; \} \| `null`; \} \| `null`; `publishedAt`: `string` \| `null`; `slug`: \{ `current`: `string`; \} \| `null`; `title`: `string` \| `null`; \} \| `null`

Defined in: [sanity/lib/queries.ts:192](https://github.com/dannyboy2323/awtb/blob/fd4bde2d2d61438bf5a9ad9347e8bd7c3e178d65/sanity/lib/queries.ts#L192)

Fully dereferenced story payload returned by [storyBySlugQuery](../variables/storyBySlugQuery.md).
