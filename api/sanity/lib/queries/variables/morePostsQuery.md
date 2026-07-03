[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / morePostsQuery

# Variable: morePostsQuery

> `const` **morePostsQuery**: "\n  \*\[\_type == \"post\" && \_id != $skip && defined(slug.current)\] \| order(date desc, \_updatedAt desc) \[0...$limit\] \{\n    \n  \_id,\n  \"status\": select(\_originalId in path(\"drafts.\*\*\") =\> \"draft\", \"published\"),\n  \"title\": coalesce(title, \"Untitled\"),\n  \"slug\": slug.current,\n  excerpt,\n  coverImage,\n  \"date\": coalesce(date, \_updatedAt),\n  \"author\": author-\>\{firstName, lastName, picture\},\n\n  \}\n"

Defined in: [sanity/lib/queries.ts:74](https://github.com/dannyboy2323/awtb/blob/f8f849b55acf05b103ea75e59cf3f0108d36eafe/sanity/lib/queries.ts#L74)
