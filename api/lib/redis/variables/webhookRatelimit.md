[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/redis](../README.md) / webhookRatelimit

# Variable: webhookRatelimit

> `const` **webhookRatelimit**: `RegionRatelimit`

Defined in: [lib/redis.ts:18](https://github.com/dannyboy2323/awtb/blob/288eec0cd8eb41be681883132367862cde3f521c/lib/redis.ts#L18)

Rate limiter for the /api/revalidate webhook endpoint.
Allows 10 requests per 60 seconds per source IP.
