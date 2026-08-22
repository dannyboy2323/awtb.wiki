[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStoriesQuery

# Variable: allStoriesQuery

> `const` **allStoriesQuery**: "\n  \*\[\_type == \"story\" && defined(publishedAt)\] \| order(orderRank asc) \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    publishedAt,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:80](https://github.com/dannyboy2323/awtb/blob/b9cb2eebf328dd2560810a1d060720855f4cdc6e/sanity/lib/queries.ts#L80)

All published stories ordered by orderRank, for the postcard grid
