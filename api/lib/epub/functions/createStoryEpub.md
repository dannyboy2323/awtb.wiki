[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/epub](../README.md) / createStoryEpub

# Function: createStoryEpub()

> **createStoryEpub**(`story`, `dependencies?`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/epub.ts:247](https://github.com/dannyboy2323/awtb/blob/fd4bde2d2d61438bf5a9ad9347e8bd7c3e178d65/lib/epub.ts#L247)

Builds a standards-compliant EPUB 3 archive with offline story text and images.

The EPUB mimetype is deliberately inserted first and stored without compression,
as required by the EPUB container specification. Remaining files are compressed.

## Parameters

### story

[`EpubStory`](../interfaces/EpubStory.md)

### dependencies?

[`EpubDependencies`](../interfaces/EpubDependencies.md) = `{}`

## Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>
