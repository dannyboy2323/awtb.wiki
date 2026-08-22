[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / sitemapData

# Variable: sitemapData

> `const` **sitemapData**: "\n  \*\[\_type == \"page\" && defined(slug.current)\] \| order(\_type asc) \{\n    \"slug\": slug.current,\n    \_type,\n    \_updatedAt,\n  \}\n"

Defined in: [sanity/lib/queries.ts:61](https://github.com/dannyboy2323/awtb/blob/2681f71edb358fde2a1da7193d38e350c6e4ce01/sanity/lib/queries.ts#L61)

Sitemap source — all published `page` documents. The starter query also
unioned `post`; that document type has been removed.
