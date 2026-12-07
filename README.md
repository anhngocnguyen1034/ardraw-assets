# ardraw-assets

Remote content for the **AR Draw – Sketch & Trace** Android app (`com.nnastudio.sketch.ardraw`):
drawing topics and their images. Served free through jsDelivr:

```
https://cdn.jsdelivr.net/gh/anhngocnguyen1034/ardraw-assets@main/<folder>/manifest.json
```

| Folder | Manifest | Files |
|---|---|---|
| `topics/` | `topics[]` with `id`, `name`, `cover`, `images[]` (paths relative to `baseUrl`) | `topics/<topic-id>/*.webp` |

## Adding content

1. Add the images under `topics/<topic-id>/`, then the entry in `topics/manifest.json`
   (paths are relative to its `baseUrl`).
2. Bump `version` in the manifest.
3. Push to `main`, then purge the CDN cache so devices see it right away
   (otherwise jsDelivr refreshes `@main` within ~12 h):

```
curl https://purge.jsdelivr.net/gh/anhngocnguyen1034/ardraw-assets@main/topics/manifest.json
```

## Where the app reads this from

The app fetches the manifest from its own static endpoint and resolves every image against the
manifest's `baseUrl` — so the images already come from this repo without an app release.
To serve the manifest from here as well, point `DrawingTopicRepository.STATIC_BASE` at
`https://cdn.jsdelivr.net/gh/anhngocnguyen1034/ardraw-assets@main/` and the `@GET` path at
`topics/manifest.json`.
