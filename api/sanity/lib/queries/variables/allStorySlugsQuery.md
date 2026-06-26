[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStorySlugsQuery

# Variable: allStorySlugsQuery

> `const` **allStorySlugsQuery**: "\n  \*\[\_type == \"story\" && defined(slug.current)\] \{\n    \"slug\": slug.current,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:166](https://github.com/dannyboy2323/awtb/blob/91a849618758c3d726f17e125a5925859ce13582/sanity/lib/queries.ts#L166)

All story slugs — used in generateStaticParams
