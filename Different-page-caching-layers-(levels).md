There are several places to cache a web page, and it is also possible to cache them in multiple locations simultaneously. That’s why the notion of “page cache level” (or "layers") is an important concept.

In our terminology, we determine the level by how close the cached content is to the web browser. The higher the level, and the closer to the browser it is. A web page view from a browser schematically looks like this:

`Browser` <- `CDN` (level-2) <- `webserver` (level-1) <- `CMS` code+DB (level-0)

Using visible public information, ismypagecached can quickly detect several layers of caching and give you instant visibility about what’s going on. 

Among several data types being returned, the most important is an array of cache layers, like this:
```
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
```

The above example shows the page is cached by the NitroPack plugin (CMS code). It detects the presence of Cloudflare (CDN), but Cloudflare doesn’t seem to be caching the page when ismypagecached looked at it.

## Should you have multiple levels of page caching?

Typically, no. 

Having multiple levels of caching can create confusion because most people don’t purge the various caches in the proper order. Users will be confused as to why the content isn’t updated on the public site etc. 
If you’re not a developer, consult your developer to pick one strategy that fits your situation and budget.

"More caching" is not always "better"

