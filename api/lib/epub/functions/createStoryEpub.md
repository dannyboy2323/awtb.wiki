[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/epub](../README.md) / createStoryEpub

# Function: createStoryEpub()

> **createStoryEpub**(`story`, `dependencies?`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/epub.ts:247](https://github.com/dannyboy2323/awtb/blob/477b41dafa7c042fb86c5f265bfb3a3ca0dd5ae3/lib/epub.ts#L247)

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
