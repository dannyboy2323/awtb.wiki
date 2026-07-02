[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyCoverQuery

# Variable: storyCoverQuery

> `const` **storyCoverQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    coverImage,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:129](https://github.com/dannyboy2323/awtb/blob/376475d0b91599c54b06a02e5b89162b6a71686f/sanity/lib/queries.ts#L129)

Story cover page data
