[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyPageQuery

# Variable: storyPageQuery

> `const` **storyPageQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    title,\n    \"page\": pages\[$pageIndex\] \{\n      panels\[\] \{\n        image,\n        alt,\n        caption\n      \},\n      prose\n    \},\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:140](https://github.com/dannyboy2323/awtb/blob/afcebaf7e8ff9c420134aacd0bbcf49f974160be/sanity/lib/queries.ts#L140)

Single story page — panels and prose
