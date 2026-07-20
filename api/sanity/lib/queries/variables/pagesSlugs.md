[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / pagesSlugs

# Variable: pagesSlugs

> `const` **pagesSlugs**: "\n  \*\[\_type == \"page\" && defined(slug.current)\]\n  \{\"slug\": slug.current\}\n"

Defined in: [sanity/lib/queries.ts:70](https://github.com/dannyboy2323/awtb/blob/e2e61bc66b15892ae0d8733f6f9b142b19c3ec13/sanity/lib/queries.ts#L70)

Returns all published page slugs for static route generation.
