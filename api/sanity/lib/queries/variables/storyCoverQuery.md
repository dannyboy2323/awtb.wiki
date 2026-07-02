[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyCoverQuery

# Variable: storyCoverQuery

> `const` **storyCoverQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    coverImage,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:129](https://github.com/dannyboy2323/awtb/blob/0ae0389ea937d6f2094cb6231b2e79e172ea98d8/sanity/lib/queries.ts#L129)

Story cover page data
