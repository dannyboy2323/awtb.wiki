[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/epub](../README.md) / EpubDependencies

# Interface: EpubDependencies

Defined in: [lib/epub.ts:35](https://github.com/dannyboy2323/awtb/blob/fd4bde2d2d61438bf5a9ad9347e8bd7c3e178d65/lib/epub.ts#L35)

Injectable network boundary used to make EPUB image downloads testable.

## Properties

### fetchImage?

> `optional` **fetchImage?**: (`url`) => `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [lib/epub.ts:36](https://github.com/dannyboy2323/awtb/blob/fd4bde2d2d61438bf5a9ad9347e8bd7c3e178d65/lib/epub.ts#L36)

#### Parameters

##### url

`string`

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>
