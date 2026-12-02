# Saymanhwa

Website: [https://vyrnexis-e16s.github.io/saymanhwa-extension/](https://vyrnexis-e16s.github.io/saymanhwa-extension/)

Paperback **0.9** source for [saymanhwa.net](https://saymanhwa.net).

The repository uses the same layout as the other public 0.9 registries: TypeScript under `src/<Id>/` with `pbconfig.ts`, `main.ts`, and `static/icon.png`, bundled by `@paperback/toolchain` **1.0.0-alpha.92**.

## Installation

On a device running Paperback 0.9, open the [listing website](https://vyrnexis-e16s.github.io/saymanhwa-extension/):

```
https://vyrnexis-e16s.github.io/saymanhwa-extension/
```

Use **Add to Paperback**, then install **Saymanhwa**. The app reads `versioning.json` from that Pages URL.

## What the source reads

- Discover: `/en/popular`, `/en/latest`
- Search: `/en/series?q=`
- Title pages: the site’s series layout
- Reader: public page images from `div.reader-pages`

Chapters that require a site login stay behind that login.

## Related 0.9 repositories

- [inkdex/template-extensions](https://github.com/inkdex/template-extensions)
- [inkdex/general-extensions](https://github.com/inkdex/general-extensions)
- [TheNetsky/netskys-extensions](https://github.com/TheNetsky/netskys-extensions)
- [Nicartjay/PaperbackExt](https://github.com/Nicartjay/PaperbackExt)
- [Paperback-iOS/extensions-default](https://github.com/Paperback-iOS/extensions-default)

## Licence

GPL-3.0-or-later
