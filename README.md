# ab-media

Media files (images, small videos, fonts) used by Conversion Rate Store A/B test scripts, served from GitHub Pages:

```
https://cdn-ab.conversionrate.store/ab-media/<client>/<test-name>/<file>
```

**Do not edit this repository by hand.** The files live next to the test code in the private [ab-tests-src](https://github.com/Conversion-Rate-Store/ab-tests-src) repository, in `tests/<client>/<test-name>/media/`. When a PR is merged there, its CI copies the changed tests' media files here; the [Deploy to GitHub Pages](.github/workflows/pages.yml) workflow then publishes them. The test scripts themselves are published to [ab-tests](https://github.com/Conversion-Rate-Store/ab-tests).

`cdn-ab.conversionrate.store` is the custom domain of the organization's GitHub Pages site ([Conversion-Rate-Store.github.io](https://github.com/Conversion-Rate-Store/Conversion-Rate-Store.github.io)). Older `https://conversion-rate-store.github.io/ab-media/...` URLs redirect there and keep working.

Changes reach live sites within about 10 minutes of the deployment finishing, because GitHub Pages caches files.

## Rules

- This repository is **public**: everything in it is served to anyone.
- Files and folders are never renamed, moved or deleted: a running test may still load them.
