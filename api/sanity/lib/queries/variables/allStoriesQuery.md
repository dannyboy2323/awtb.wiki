[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStoriesQuery

# Variable: allStoriesQuery

> `const` **allStoriesQuery**: "\n  \*\[\_type == \"story\" && defined(publishedAt)\] \| order(orderRank asc) \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    publishedAt,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:108](https://github.com/dannyboy2323/awtb/blob/4164a76cc3d3148bfcc298e0f0f8541b4d0a7dd4/sanity/lib/queries.ts#L108)

All published stories ordered by orderRank, for the postcard grid
