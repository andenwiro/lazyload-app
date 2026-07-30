# Lazyload Shopify Apps from `content_for_header`

Defer third-party Shopify app scripts so they do not block initial page load. App URLs are extracted from `content_for_header`, then injected only after the first user scroll.

## How it works

Shopify injects app scripts via `{{ content_for_header }}`. One of those scripts defines an `asyncLoad` function with a `var urls = [...]` list of app script URLs.

This setup:

1. Captures `content_for_header`
2. Rewrites that output so apps are **not** loaded immediately
3. Stores the app URLs on `window.shopifyAppUrls`
4. Loads those scripts later on first scroll

```
content_for_header
        │
        ▼
 header-scripts.liquid
  - intercept asyncLoad URLs
  - expose window.shopifyAppUrls
  - defer remaining header scripts
        │
        ▼
  delay-load.liquid (footer)
  - wait for first scroll
  - inject scripts from window.shopifyAppUrls
```

## Files

| File | Role |
|------|------|
| `layout/theme.liquid` | Captures `content_for_header` and wires the two snippets |
| `snippet/header-scripts.liquid` | Parses header HTML and unloads apps |
| `snippet/delay-load.liquid` | Loads apps after interaction |

## Usage

### 1. Capture and rewrite `content_for_header`

In `layout/theme.liquid`:

```liquid
<head>
  {%- capture header_scripts -%}
    {{ content_for_header }}
  {%- endcapture -%}
  {%- render 'header-scripts',
    content: header_scripts,
    unload_apps: true,
    remove_apps: remove_apps
  -%}
</head>
```

Do **not** output `{{ content_for_header }}` directly when `unload_apps` is enabled — pass the captured string into `header-scripts` instead.

### 2. Delay-load apps in the footer

```liquid
<body>
  {{ content_for_layout }}

  {%- render 'delay-load',
    urls: urls,
    snippets: '',
    on_delay_load: on_delay_load,
    load_apps: true,
    delay: 1000,
    delay_load: true
  -%}
</body>
```

## Snippet parameters

### `header-scripts`

| Parameter | Type | Description |
|-----------|------|-------------|
| `content` | string | Captured `content_for_header` HTML |
| `unload_apps` | boolean | When `true`, intercept app URLs and defer other header scripts |
| `remove_apps` | string | Optional `\|`-separated substrings; matching app URLs are dropped |

### `delay-load`

| Parameter | Type | Description |
|-----------|------|-------------|
| `delay_load` | boolean | When `true`, load apps on first scroll |
| `load_apps` | boolean | Intended to control whether apps are loaded (used with the delay flow) |
| `urls` | string | Extra URLs (`\|`-separated); reserved for extension |
| `snippets` | string | Extra Liquid/JS injected into the delay script |
| `on_delay_load` | string | Extra JS run after apps start loading |
| `delay` | number | Reserved delay value (ms) |

## What `header-scripts` does

When `unload_apps` is `true`:

1. Splits the captured header on `<script>`
2. Finds the script that contains `asyncLoad`
3. Reads the original `var urls = [...]` list
4. Optionally filters URLs using `remove_apps`
5. Replaces that assignment with:

   ```js
   window.shopifyAppUrls = [ /* remaining app urls */ ];
   ```

6. Converts other header scripts from `async` to `defer`

When `unload_apps` is `false`, the original `content_for_header` is output unchanged.

### Example: remove specific apps

```liquid
{%- assign remove_apps = 'some-app-cdn.com|another-app.js' -%}

{%- render 'header-scripts',
  content: header_scripts,
  unload_apps: true,
  remove_apps: remove_apps
-%}
```

Any URL containing one of those substrings is excluded from `window.shopifyAppUrls`.

## What `delay-load` does

When `delay_load` is `true`, it registers a one-time scroll listener:

```js
window.addEventListener('scroll', delayLoad, { once: true, passive: true });
```

On first scroll, `delayLoad`:

1. Deduplicates `window.shopifyAppUrls`
2. Creates a `<script defer>` tag for each URL
3. Inserts them into the document
4. Runs any `on_delay_load` callback code

Until the user scrolls, those app scripts stay unloaded.

## Notes

- Apps that rely on running immediately on page load may behave differently when deferred.
- `remove_apps` matches substrings inside URL strings, not full Shopify app IDs.
- Keep `header-scripts` in `<head>` and `delay-load` near the end of `<body>` so URLs are exposed before the delayed loader runs.
