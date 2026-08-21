[**Postcard Stories — API Docs**](../../../../README.md)

***

[Postcard Stories — API Docs](../../../../README.md) / [components/public/StoryReader](../README.md) / normalizeBlocks

# Function: normalizeBlocks()

> **normalizeBlocks**(`blocks`): [`BodyBlock`](../type-aliases/BodyBlock.md)[]

Defined in: [components/public/StoryReader.tsx:94](https://github.com/dannyboy2323/awtb/blob/6029a51e221b528458bbebf16cde74e4c891fad5/components/public/StoryReader.tsx#L94)

normalizeBlocks

Guarantees every block has a globally unique _key for a given body snapshot.
Sanity's pages[] -> flat body migration can leave duplicate or missing _key
values; because the key -> block Map (keyIndex) is keyed by _key, duplicates
would silently overwrite earlier blocks and drop their content from the
rendered pages. Re-keying as blk-{index}-{original} makes every key unique
and stable, preventing that content loss.

## Parameters

### blocks

[`BodyBlock`](../type-aliases/BodyBlock.md)[]

Raw Portable Text blocks from Sanity.

## Returns

[`BodyBlock`](../type-aliases/BodyBlock.md)[]

A new array with each _key replaced by blk-{i}-{original}.
