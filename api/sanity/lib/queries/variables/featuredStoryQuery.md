[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / featuredStoryQuery

# Variable: featuredStoryQuery

> `const` **featuredStoryQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:91](https://github.com/dannyboy2323/awtb/blob/ebb37b8f49519cc874a142df736f36f079d8ed6e/sanity/lib/queries.ts#L91)

Featured story for the above-the-fold hero
