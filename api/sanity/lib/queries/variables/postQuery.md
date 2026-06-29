[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / postQuery

# Variable: postQuery

> `const` **postQuery**: "\n  \*\[\_type == \"post\" && slug.current == $slug\] \[0\] \{\n    content\[\]\{\n    ...,\n    markDefs\[\]\{\n      ...,\n      \n  \_type == \"link\" =\> \{\n    \"page\": page-\>slug.current,\n    \"post\": post-\>slug.current\n  \}\n\n    \}\n  \},\n    \n  \_id,\n  \"status\": select(\_originalId in path(\"drafts.\*\*\") =\> \"draft\", \"published\"),\n  \"title\": coalesce(title, \"Untitled\"),\n  \"slug\": slug.current,\n  excerpt,\n  coverImage,\n  \"date\": coalesce(date, \_updatedAt),\n  \"author\": author-\>\{firstName, lastName, picture\},\n\n  \}\n"

Defined in: [sanity/lib/queries.ts:80](https://github.com/dannyboy2323/awtb/blob/bc70603a4e9cb6795bd63c1b4ccef677c2b2246a/sanity/lib/queries.ts#L80)
