[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/share](../README.md) / getShareDestinations

# Function: getShareDestinations()

> **getShareDestinations**(`url`, `title`): [`ShareDestination`](../type-aliases/ShareDestination.md)[]

Defined in: [lib/share.ts:36](https://github.com/dannyboy2323/awtb/blob/e2e61bc66b15892ae0d8733f6f9b142b19c3ec13/lib/share.ts#L36)

Builds the complete desktop sharing menu for the current page.

Instagram does not expose a web sharing endpoint, so that destination copies
the URL for pasting. The final AddToAny item exposes its broader service list.

## Parameters

### url

`string`

### title

`string`

## Returns

[`ShareDestination`](../type-aliases/ShareDestination.md)[]
