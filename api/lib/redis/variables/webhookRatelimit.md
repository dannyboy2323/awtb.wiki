[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/redis](../README.md) / webhookRatelimit

# Variable: webhookRatelimit

> `const` **webhookRatelimit**: `RegionRatelimit`

Defined in: [lib/redis.ts:18](https://github.com/dannyboy2323/awtb/blob/99280690788e617ae043b0a9d36ff61df5d3c3bb/lib/redis.ts#L18)

Rate limiter for the /api/revalidate webhook endpoint.
Allows 10 requests per 60 seconds per source IP.
