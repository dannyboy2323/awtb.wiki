[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / featuredStoryQuery

# Variable: featuredStoryQuery

> `const` **featuredStoryQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:119](https://github.com/dannyboy2323/awtb/blob/11de38b00af0ac434956fc7ce12562a7f08cac92/sanity/lib/queries.ts#L119)

Featured story for the above-the-fold hero
