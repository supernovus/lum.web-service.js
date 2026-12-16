# lum.web-service.js

A package for defining web service APIs in web apps.

## DEPRECATION NOTICE

This package is going to be retired. The newer [@lumjs/web-fetch] package is
a more modern replacement for it that is far more modular and easy to use.

## Summary

While this was started as a port of my old webservice.js, the core backend
was re-written from the ground up, and uses the [Fetch], [URL], and [File]
APIs that all modern browsers support.

If the client browser doesn't support those APIs, this library is useless,
but if the browser doesn't support those APIs, it's ancient, obsolete,
and entirely unsupported. YMMV.

## [Examples](docs/EXAMPLES.md)

## Official URLs

This library can be found in two places:

 * [Github](https://github.com/supernovus/lum.web-service.js)
 * [NPM](https://www.npmjs.com/package/@lumjs/web-service)

## Author

Timothy Totten <2010@totten.ca>

## License

[MIT](https://spdx.org/licenses/MIT.html)


[Fetch]: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
[URL]: https://developer.mozilla.org/en-US/docs/Web/API/URL_API
[File]: https://developer.mozilla.org/en-US/docs/Web/API/File_API
[@lumjs/web-fetch]: https://github.com/supernovus/lum.web-fetch.js
