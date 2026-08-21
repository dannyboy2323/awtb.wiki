[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStoriesQuery

# Variable: allStoriesQuery

> `const` **allStoriesQuery**: "\n  \*\[\_type == \"story\" && defined(publishedAt)\] \| order(orderRank asc) \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    publishedAt,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:80](https://github.com/dannyboy2323/awtb/blob/6029a51e221b528458bbebf16cde74e4c891fad5/sanity/lib/queries.ts#L80)

All published stories ordered by orderRank, for the postcard grid
