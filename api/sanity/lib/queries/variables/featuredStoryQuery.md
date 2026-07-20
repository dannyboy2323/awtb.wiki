[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / featuredStoryQuery

# Variable: featuredStoryQuery

> `const` **featuredStoryQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:91](https://github.com/dannyboy2323/awtb/blob/bc19a9dfa89aa44bd35c69e6265f99a53ffc5e73/sanity/lib/queries.ts#L91)

Featured story for the above-the-fold hero
