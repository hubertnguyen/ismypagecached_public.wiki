# IsMyPageCached API (coming soon)

The API is currently under internal testing and will be made available to developers who have requested an early access.

## BASE URL

To be determined, sorry!

## Endpoint route `/` `GET`

### URL Params

**Required:**
 
   `url=[url]` 

The URL of a webpage for which we want to discover the various visible caching layers. Example: '?url=https://www.ubergizmo.com'

### Success Response

Code: 200

Content

```
{
    "build": "BUILD_STRING",
    "date_utc": "MM/DD/YYYY H:M:S am/pm",
    "site_ttfb_ms": INTEGER ,
    "cache_layers": [{
        "name": "CACHE LAYER NAME",
        "level": "CACHE LAYER LEVEL DESCRIPTION",
        "level_int": INTEGER ,
        "hit": BOOLEAN
    }],
    "http_headers": {
        "Key_1": "Value_1",
        "Key_2": "Value_2",
    }
}
```
