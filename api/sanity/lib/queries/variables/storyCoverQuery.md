[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyCoverQuery

# Variable: storyCoverQuery

> `const` **storyCoverQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    coverImage,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:101](https://github.com/dannyboy2323/awtb/blob/d76f17427bcbf57e76f33049a61d35a9c3e1c953/sanity/lib/queries.ts#L101)

Story cover page data
