[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStoriesQuery

# Variable: allStoriesQuery

> `const` **allStoriesQuery**: "\n  \*\[\_type == \"story\" && defined(publishedAt)\] \| order(orderRank asc) \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    publishedAt,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:77](https://github.com/dannyboy2323/awtb/blob/86530b61c5df301c0df0675ff41d912e50f4a6e2/sanity/lib/queries.ts#L77)

All published stories ordered by orderRank, for the postcard grid
