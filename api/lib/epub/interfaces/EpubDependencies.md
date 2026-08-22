[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/epub](../README.md) / EpubDependencies

# Interface: EpubDependencies

Defined in: [lib/epub.ts:35](https://github.com/dannyboy2323/awtb/blob/2681f71edb358fde2a1da7193d38e350c6e4ce01/lib/epub.ts#L35)

Injectable network boundary used to make EPUB image downloads testable.

## Properties

### fetchImage?

> `optional` **fetchImage?**: (`url`) => `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/epub.ts:36](https://github.com/dannyboy2323/awtb/blob/2681f71edb358fde2a1da7193d38e350c6e4ce01/lib/epub.ts#L36)

#### Parameters

##### url

`string`

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>
