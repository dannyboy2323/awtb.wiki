[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyBySlugQuery

# Variable: storyBySlugQuery

> `const` **storyBySlugQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    slug,\n    publishedAt,\n    \"pages\": pages\[\]-\> \{\n      \_id,\n      \_key,\n      \"panels\": panels\[\]-\> \{\n        \_id,\n        alt,\n        caption,\n        \"image\": image \{\n          asset-\> \{\n            \_id,\n            url,\n            metadata \{\n              dimensions \{\n                width,\n                height\n              \}\n            \}\n          \},\n          hotspot,\n          crop\n        \}\n      \},\n      prose\n    \}\n  \}\n"

Defined in: [sanity/lib/queries.ts:182](https://github.com/dannyboy2323/awtb/blob/ecdab0bca74daab8f7609033bb0a9b15d8d835f9/sanity/lib/queries.ts#L182)

Story reader query — fetches a full story with all pages and panels.

Fetches a complete story by slug, including all ordered pages,
each page's 6 panels (with image asset URLs), and rich-text prose.

Panels are fetched with asset metadata so we can use urlForImage()
to build optimized WebP URLs at render time.
