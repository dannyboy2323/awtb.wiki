[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStoriesQuery

# Variable: allStoriesQuery

> `const` **allStoriesQuery**: "\n  \*\[\_type == \"story\" && defined(publishedAt)\] \| order(orderRank asc) \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    publishedAt,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:80](https://github.com/dannyboy2323/awtb/blob/fd4bde2d2d61438bf5a9ad9347e8bd7c3e178d65/sanity/lib/queries.ts#L80)

All published stories ordered by orderRank, for the postcard grid
