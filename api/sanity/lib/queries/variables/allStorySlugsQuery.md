[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStorySlugsQuery

# Variable: allStorySlugsQuery

> `const` **allStorySlugsQuery**: "\n  \*\[\_type == \"story\" && defined(slug.current)\] \{\n    \"slug\": slug.current,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:166](https://github.com/dannyboy2323/awtb/blob/32f773be44b5a66325a3c932b0db0ff72aa4185a/sanity/lib/queries.ts#L166)

All story slugs — used in generateStaticParams
