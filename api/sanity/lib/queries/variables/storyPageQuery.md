[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / storyPageQuery

# Variable: storyPageQuery

> `const` **storyPageQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    title,\n    \"page\": pages\[$pageIndex\] \{\n      panels\[\] \{\n        image,\n        alt,\n        caption\n      \},\n      prose\n    \},\n    \"pageCount\": count(pages)\n  \}\n"

Defined in: [sanity/lib/queries.ts:112](https://github.com/dannyboy2323/awtb/blob/5965aba434ba9e8e8d97a25a70e0621e3379ee36/sanity/lib/queries.ts#L112)

Single story page — panels and prose
