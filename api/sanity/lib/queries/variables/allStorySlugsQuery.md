[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allStorySlugsQuery

# Variable: allStorySlugsQuery

> `const` **allStorySlugsQuery**: "\n  \*\[\_type == \"story\" && defined(slug.current)\] \{\n    \"slug\": slug.current,\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:166](https://github.com/dannyboy2323/awtb/blob/0e271e8a71286e9e4484b25869028214863d2718/sanity/lib/queries.ts#L166)

All story slugs — used in generateStaticParams
