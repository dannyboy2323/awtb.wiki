[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / getPageQuery

# Variable: getPageQuery

> `const` **getPageQuery**: "\n  \*\[\_type == 'page' && slug.current == $slug\]\[0\]\{\n    \_id,\n    \_type,\n    name,\n    slug,\n    heading,\n    subheading,\n    \"pageBuilder\": pageBuilder\[\]\{\n      ...,\n      \_type == \"callToAction\" =\> \{\n        ...,\n        button \{\n          ...,\n          \n  link \{\n      ...,\n      \n  \_type == \"link\" =\> \{\n    \"page\": page-\>slug.current\n  \}\n\n      \}\n\n        \}\n      \},\n      \_type == \"infoSection\" =\> \{\n        content\[\]\{\n          ...,\n          markDefs\[\]\{\n            ...,\n            \n  \_type == \"link\" =\> \{\n    \"page\": page-\>slug.current\n  \}\n\n          \}\n        \}\n      \},\n    \},\n  \}\n"

Defined in: [sanity/lib/queries.ts:27](https://github.com/dannyboy2323/awtb/blob/ebb37b8f49519cc874a142df736f36f079d8ed6e/sanity/lib/queries.ts#L27)

Fetches a page and dereferences its page-builder link fields.
