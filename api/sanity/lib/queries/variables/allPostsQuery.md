[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / allPostsQuery

# Variable: allPostsQuery

> `const` **allPostsQuery**: "\n  \*\[\_type == \"post\" && defined(slug.current)\] \| order(date desc, \_updatedAt desc) \{\n    \n  \_id,\n  \"status\": select(\_originalId in path(\"drafts.\*\*\") =\> \"draft\", \"published\"),\n  \"title\": coalesce(title, \"Untitled\"),\n  \"slug\": slug.current,\n  excerpt,\n  coverImage,\n  \"date\": coalesce(date, \_updatedAt),\n  \"author\": author-\>\{firstName, lastName, picture\},\n\n  \}\n"

Defined in: [sanity/lib/queries.ts:68](https://github.com/dannyboy2323/awtb/blob/c40aec56994ec051db4b98473c82382d4805513a/sanity/lib/queries.ts#L68)
