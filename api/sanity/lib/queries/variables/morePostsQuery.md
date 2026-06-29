[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / morePostsQuery

# Variable: morePostsQuery

> `const` **morePostsQuery**: "\n  \*\[\_type == \"post\" && \_id != $skip && defined(slug.current)\] \| order(date desc, \_updatedAt desc) \[0...$limit\] \{\n    \n  \_id,\n  \"status\": select(\_originalId in path(\"drafts.\*\*\") =\> \"draft\", \"published\"),\n  \"title\": coalesce(title, \"Untitled\"),\n  \"slug\": slug.current,\n  excerpt,\n  coverImage,\n  \"date\": coalesce(date, \_updatedAt),\n  \"author\": author-\>\{firstName, lastName, picture\},\n\n  \}\n"

Defined in: [sanity/lib/queries.ts:74](https://github.com/dannyboy2323/awtb/blob/26a16df48dfc805bb8b2d01557769684b28a6cd2/sanity/lib/queries.ts#L74)
