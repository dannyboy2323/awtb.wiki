[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / sitemapData

# Variable: sitemapData

> `const` **sitemapData**: "\n  \*\[\_type == \"page\" && defined(slug.current)\] \| order(\_type asc) \{\n    \"slug\": slug.current,\n    \_type,\n    \_updatedAt,\n  \}\n"

Defined in: [sanity/lib/queries.ts:59](https://github.com/dannyboy2323/awtb/blob/abba1f80f5708988b083f7e65debb67696490029/sanity/lib/queries.ts#L59)

Sitemap source — all published `page` documents. The starter query also
unioned `post`; that document type has been removed.
