[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allPostsQuery

# Variable: allPostsQuery

> `const` **allPostsQuery**: "\n  \*\[\_type == \"post\" && defined(slug.current)\] \| order(date desc, \_updatedAt desc) \{\n    \n  \_id,\n  \"status\": select(\_originalId in path(\"drafts.\*\*\") =\> \"draft\", \"published\"),\n  \"title\": coalesce(title, \"Untitled\"),\n  \"slug\": slug.current,\n  excerpt,\n  coverImage,\n  \"date\": coalesce(date, \_updatedAt),\n  \"author\": author-\>\{firstName, lastName, picture\},\n\n  \}\n"

Defined in: [sanity/lib/queries.ts:68](https://github.com/dannyboy2323/awtb/blob/90ff0f314e6b7381209b2fadb45326d16190a909/sanity/lib/queries.ts#L68)
