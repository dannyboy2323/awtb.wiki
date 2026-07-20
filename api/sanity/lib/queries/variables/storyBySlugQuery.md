[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyBySlugQuery

# Variable: storyBySlugQuery

> `const` **storyBySlugQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    slug,\n    publishedAt,\n    \"coverImage\": coverImage \{\n      alt,\n      \"asset\": asset-\> \{\n        \_id,\n        url,\n        metadata \{ dimensions \{ width, height \} \}\n      \}\n    \},\n    \"coverImagePortrait\": coverImagePortrait \{\n      alt,\n      \"asset\": asset-\> \{\n        \_id,\n        url,\n        metadata \{ dimensions \{ width, height \} \}\n      \}\n    \},\n    \"body\": body\[\] \{\n      ...,\n      \_type == \"panelImage\" =\> \{\n        ...,\n        \"image\": image \{\n          \"asset\": asset-\> \{\n            \_id,\n            url,\n            metadata \{ dimensions \{ width, height \} \}\n          \}\n        \}\n      \}\n    \}\n  \}\n"

Defined in: [sanity/lib/queries.ts:153](https://github.com/dannyboy2323/awtb/blob/ac274621887fccd0888e221e08830c6435adaa38/sanity/lib/queries.ts#L153)

Story reader query — fetches a full story with all pages and panels.

Fetches a complete story by slug, including its cover images and the full
`body` Portable Text array. Panel images embedded in the body are fetched
with asset URL + dimension metadata so urlForImage() can build optimized
WebP URLs at render time.
