[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / sitemapData

# Variable: sitemapData

> `const` **sitemapData**: "\n  \*\[\_type == \"page\" \|\| \_type == \"post\" && defined(slug.current)\] \| order(\_type asc) \{\n    \"slug\": slug.current,\n    \_type,\n    \_updatedAt,\n  \}\n"

Defined in: [sanity/lib/queries.ts:60](https://github.com/dannyboy2323/awtb/blob/4164a76cc3d3148bfcc298e0f0f8541b4d0a7dd4/sanity/lib/queries.ts#L60)
