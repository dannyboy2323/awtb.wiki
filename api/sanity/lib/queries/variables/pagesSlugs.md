[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / pagesSlugs

# Variable: pagesSlugs

> `const` **pagesSlugs**: "\n  \*\[\_type == \"page\" && defined(slug.current)\]\n  \{\"slug\": slug.current\}\n"

Defined in: [sanity/lib/queries.ts:70](https://github.com/dannyboy2323/awtb/blob/7ee73c55d5f8d2d519d25f582aeee7c6db5fd41e/sanity/lib/queries.ts#L70)

Returns all published page slugs for static route generation.
