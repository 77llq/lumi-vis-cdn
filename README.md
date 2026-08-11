# lumi-vis-cdn

Temporary public CDN assets for Lumi Standard Chart (and related vis-skill UMD bundles).

## Standard Chart

jsDelivr mirror (China):

```text
https://cdn.jsdmirror.com/gh/77llq/lumi-vis-cdn@<sha>/aime/vis-skill-assets/standardchart/bundle.umd.min.js
```

jsDelivr:

```text
https://cdn.jsdelivr.net/gh/77llq/lumi-vis-cdn@<sha>/aime/vis-skill-assets/standardchart/bundle.umd.min.js
```

Lumi / runtime:

```js
window.STANDARD_CHART_BUNDLE_URL =
  "https://cdn.jsdmirror.com/gh/77llq/lumi-vis-cdn@<sha>/aime/vis-skill-assets/standardchart/bundle.umd.min.js";
```

Pin `@<sha>` (or a tag) in production; `@main` works for temporary demos but can break caches unpredictably.
