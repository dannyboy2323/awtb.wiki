[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / getPageQuery

# Variable: getPageQuery

> `const` **getPageQuery**: "\n  \*\[\_type == 'page' && slug.current == $slug\]\[0\]\{\n    \_id,\n    \_type,\n    name,\n    slug,\n    heading,\n    subheading,\n    \"pageBuilder\": pageBuilder\[\]\{\n      ...,\n      \_type == \"callToAction\" =\> \{\n        ...,\n        button \{\n          ...,\n          \n  link \{\n      ...,\n      \n  \_type == \"link\" =\> \{\n    \"page\": page-\>slug.current,\n    \"post\": post-\>slug.current\n  \}\n\n      \}\n\n        \}\n      \},\n      \_type == \"infoSection\" =\> \{\n        content\[\]\{\n          ...,\n          markDefs\[\]\{\n            ...,\n            \n  \_type == \"link\" =\> \{\n    \"page\": page-\>slug.current,\n    \"post\": post-\>slug.current\n  \}\n\n          \}\n        \}\n      \},\n    \},\n  \}\n"

Defined in: [sanity/lib/queries.ts:30](https://github.com/dannyboy2323/awtb/blob/525a44c85ca2a78c81b83f4c74dbf96172a74b5b/sanity/lib/queries.ts#L30)
