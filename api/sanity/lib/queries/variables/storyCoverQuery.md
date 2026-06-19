[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyCoverQuery

# Variable: storyCoverQuery

> `const` **storyCoverQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    coverImage,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:129](https://github.com/dannyboy2323/awtb/blob/44a94e6eed4e7883ed92f7b6043b65b38934d4bb/sanity/lib/queries.ts#L129)

Story cover page data
