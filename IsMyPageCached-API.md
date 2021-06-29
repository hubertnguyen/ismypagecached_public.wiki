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
Example with ONE cache layer : ?url=https://www.ubergizmo.com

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

Example with TWO cache layers: ?url=https://www.thefooddictator.com/

```
{
    "build": "1.016",
    "date_utc": "06\/29\/2021 03:19:13 pm",
    "site_ttfb_ms": 393,
    "cache_layers": [{
        "name": "Nitropack",
        "level": "plugin",
        "level_int": 0,
        "hit": true
    }, {
        "name": "Cloudflare APO",
        "level": "cdn",
        "level_int": 2,
        "hit": false
    }],
    "http_headers": {
        "0": "http\/1.1 200 ok",
        "cache-control": "no-cache",
        "cf-apo-via": "origin,page-rules",
        "cf-cache-status": "bypass",
        "cf-ray": "667021c52c6b3b33-sjc",
        "cf-request-id": "__ID__",
        "connection": "close",
        "content-type": "text\/html; charset=utf-8",
        "server": "cloudflare",
        "strict-transport-security": "max-age=31536000; includesubdomains; preload",
        "vary": "user-agent",
        "x-content-type-options": "nosniff",
        "x-nitro-cache": "hit",
        "x-nitro-cache-from": "drop-in",
        "x-nitro-rev": "fd811f4",
        "1": "date: tue, 29 jun 2021 15:19:13 gmt",
        "11": "expect-ct: max-age=604800, report-uri=\"https:\/\/report-uri.cloudflare.com\/cdn-cgi\/beacon\/expect-ct\"",
        "16": "report-to: {\"endpoints\":[{\"url\":\"https:\\\/\\\/a.nel.cloudflare.com\\\/report\\\/v2?s=XYZ%3d%3d\"}],\"group\":\"cf-nel\",\"max_age\":604800}",
        "17": "nel: {\"report_to\":\"cf-nel\",\"max_age\":604800}",
        "19": "alt-svc: h3-27=\":443\"; ma=86400, h3-28=\":443\"; ma=86400, h3-29=\":443\"; ma=86400, h3=\":443\"; ma=86400"
    }
}
```
