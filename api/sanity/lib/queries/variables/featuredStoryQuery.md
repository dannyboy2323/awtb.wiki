[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / featuredStoryQuery

# Variable: featuredStoryQuery

> `const` **featuredStoryQuery**: "\n  \*\[\_type == \"story\" && slug.current == $slug\]\[0\] \{\n    \_id,\n    title,\n    \"slug\": slug.current,\n    postcard\n  \}\n"

Defined in: [sanity/lib/queries.ts:119](https://github.com/dannyboy2323/awtb/blob/7e8cbe86db4f18feda9f2847e40af04b0a98e66e/sanity/lib/queries.ts#L119)

Featured story for the above-the-fold hero
