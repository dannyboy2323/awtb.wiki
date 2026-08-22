[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / sitemapData

# Variable: sitemapData

> `const` **sitemapData**: "\n  \*\[\_type == \"page\" && defined(slug.current)\] \| order(\_type asc) \{\n    \"slug\": slug.current,\n    \_type,\n    \_updatedAt,\n  \}\n"

Defined in: [sanity/lib/queries.ts:61](https://github.com/dannyboy2323/awtb/blob/fd4bde2d2d61438bf5a9ad9347e8bd7c3e178d65/sanity/lib/queries.ts#L61)

Sitemap source — all published `page` documents. The starter query also
unioned `post`; that document type has been removed.
