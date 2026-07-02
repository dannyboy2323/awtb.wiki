[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyBySlugQuery

# Variable: storyBySlugQuery

> `const` **storyBySlugQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    slug,\n    publishedAt,\n    \"coverImage\": coverImage \{\n      alt,\n      \"asset\": asset-\> \{\n        \_id,\n        url,\n        metadata \{ dimensions \{ width, height \} \}\n      \}\n    \},\n    \"coverImagePortrait\": coverImagePortrait \{\n      alt,\n      \"asset\": asset-\> \{\n        \_id,\n        url,\n        metadata \{ dimensions \{ width, height \} \}\n      \}\n    \},\n    \"pages\": pages\[\] \{\n      \_key,\n      prose\[\] \{\n        ...,\n        \_type == \"panelImage\" =\> \{\n          ...,\n          \"image\": image \{\n            \"asset\": asset-\> \{\n              \_id,\n              url,\n              metadata \{ dimensions \{ width, height \} \}\n            \}\n          \}\n        \}\n      \}\n    \}\n  \}\n"

Defined in: [sanity/lib/queries.ts:192](https://github.com/dannyboy2323/awtb/blob/56cdb3c6fa98041ac97371ab6561676be0749fbe/sanity/lib/queries.ts#L192)

ADD THIS TO sanity/lib/queries.ts
Replace the existing storyBySlugQuery and StoryBySlugQueryResult.

Changes from previous version:
  - Removed panels[] dereference (panels now live inline in prose)
  - Added coverImage with asset URL + metadata
  - Simplified pages fetch (just prose, which contains inline panelImage blocks)
