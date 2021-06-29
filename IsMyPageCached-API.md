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
Example with **one cache layer** : ?url=https://www.ubergizmo.com

```
{
    "build": "1.016",
    "date_utc": "06/29/2021 04:11:56 am",
    "site_ttfb_ms": 60,
    "cache_layers": [{
        "name": "Fastly",
        "level": "cdn",
        "level_int": 2,
        "hit": true,
        "age": 1040
    }],
    "http_headers": {
        0: "http/1.1 200 ok",
        8: "x-cacheable: yes:backend-controlled",
        10: "date: tue, 29 jun 2021 04:11:56 gmt",
        "accept-ranges": "bytes",
        "age": "1040",
        "cache-control": "max-age=0, max-age=0",
        "connection": "close",
        "content-length": "173189",
        "content-type": "text/html; charset=utf-8",
        "server": "apache/2.4",
        "vary": "accept-encoding, fastly-ssl",
        "via": "1.1 varnish",
        "x-cache": "hit",
        "x-cache-hits": "1",
        "x-frame-options": "sameorigin",
        "x-served-by": "cache-sjc10045-sjc",
        "x-ubermaxage": "1800"
    }
}
```
