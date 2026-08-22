[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/epub](../README.md) / EpubDependencies

# Interface: EpubDependencies

Defined in: [lib/epub.ts:35](https://github.com/dannyboy2323/awtb/blob/b9cb2eebf328dd2560810a1d060720855f4cdc6e/lib/epub.ts#L35)

Injectable network boundary used to make EPUB image downloads testable.

## Properties

### fetchImage?

> `optional` **fetchImage?**: (`url`) => `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/epub.ts:36](https://github.com/dannyboy2323/awtb/blob/b9cb2eebf328dd2560810a1d060720855f4cdc6e/lib/epub.ts#L36)

#### Parameters

##### url

`string`

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>
