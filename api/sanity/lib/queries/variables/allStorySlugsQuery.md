[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStorySlugsQuery

# Variable: allStorySlugsQuery

> `const` **allStorySlugsQuery**: "\n  \*\[\_type == \"story\" && defined(slug.current)\] \{\n    \"slug\": slug.current,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:138](https://github.com/dannyboy2323/awtb/blob/bc19a9dfa89aa44bd35c69e6265f99a53ffc5e73/sanity/lib/queries.ts#L138)

All story slugs — used in generateStaticParams
