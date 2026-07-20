[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/epub](../README.md) / EpubDependencies

# Interface: EpubDependencies

Defined in: [lib/epub.ts:35](https://github.com/dannyboy2323/awtb/blob/477b41dafa7c042fb86c5f265bfb3a3ca0dd5ae3/lib/epub.ts#L35)

Injectable network boundary used to make EPUB image downloads testable.

## Properties

### fetchImage?

> `optional` **fetchImage?**: (`url`) => `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/epub.ts:36](https://github.com/dannyboy2323/awtb/blob/477b41dafa7c042fb86c5f265bfb3a3ca0dd5ae3/lib/epub.ts#L36)

#### Parameters

##### url

`string`

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>
