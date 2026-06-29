[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStorySlugsQuery

# Variable: allStorySlugsQuery

> `const` **allStorySlugsQuery**: "\n  \*\[\_type == \"story\" && defined(slug.current)\] \{\n    \"slug\": slug.current,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:166](https://github.com/dannyboy2323/awtb/blob/18f89c4f2815428d2abb96c1d4750840e5f1c70f/sanity/lib/queries.ts#L166)

All story slugs — used in generateStaticParams
