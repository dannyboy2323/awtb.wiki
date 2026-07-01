[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / sitemapData

# Variable: sitemapData

> `const` **sitemapData**: "\n  \*\[\_type == \"page\" \|\| \_type == \"post\" && defined(slug.current)\] \| order(\_type asc) \{\n    \"slug\": slug.current,\n    \_type,\n    \_updatedAt,\n  \}\n"

Defined in: [sanity/lib/queries.ts:60](https://github.com/dannyboy2323/awtb/blob/580a9be31308333e1da4d0a52f744cddf62d2b42/sanity/lib/queries.ts#L60)
