[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [sanity/lib/queries](../README.md) / siteSettingsQuery

# Variable: siteSettingsQuery

> `const` **siteSettingsQuery**: "\n  \*\[\_type == \"siteSettings\"\]\[0\] \{\n    featuredStory-\> \{\n      \_id, title, \"slug\": slug.current, postcard\n    \},\n    deskBackgroundImage\n  \}\n"

Defined in: [sanity/lib/queries.ts:156](https://github.com/dannyboy2323/awtb/blob/288eec0cd8eb41be681883132367862cde3f521c/sanity/lib/queries.ts#L156)

Site settings singleton
