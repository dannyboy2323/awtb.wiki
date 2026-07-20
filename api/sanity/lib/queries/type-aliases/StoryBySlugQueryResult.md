[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / StoryBySlugQueryResult

# Type Alias: StoryBySlugQueryResult

> **StoryBySlugQueryResult** = \{ `_id`: `string`; `body`: `unknown`[] \| `null`; `coverImage`: \{ `alt`: `string` \| `null`; `asset`: \{ `_id`: `string`; `metadata`: \{ `dimensions`: \{ `height`: `number`; `width`: `number`; \}; \} \| `null`; `url`: `string`; \} \| `null`; \} \| `null`; `publishedAt`: `string` \| `null`; `slug`: \{ `current`: `string`; \} \| `null`; `title`: `string` \| `null`; \} \| `null`

Defined in: [sanity/lib/queries.ts:192](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/queries.ts#L192)

Fully dereferenced story payload returned by [storyBySlugQuery](../variables/storyBySlugQuery.md).
