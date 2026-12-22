# Shiki Transformer Color Highlight

::: warning Deprecated
This package has been moved into the official [`@shikijs/transformers`](https://github.com/shikijs/shiki) package starting with [Shiki v4.8.0](https://github.com/shikijs/shiki/releases/tag/v4.8.0) ([#1394](https://github.com/shikijs/shiki/pull/1394)). This repository is archived and no longer maintained.

**Migration:**

```bash
pnpm add @shikijs/transformers colorjs.io
```

```ts
import { transformerColorHighlight } from '@shikijs/transformers/color-highlight'
```

See the [official documentation](https://shiki.style/packages/transformers#transformercolorhighlight) and the [Shiki repository](https://github.com/shikijs/shiki) for more details.
:::

A transformer for [Shiki](https://shiki.style) that highlights colors like HEX codes. For example:

```css
.foo {
  color: #145953;
  background: #f0f0f0;
}

:root {
  --c-red-100: #ffcccc;
  --c-red-200: #ff9999;
  --c-red-300: #ff6666;
  --c-red-400: #ff3333;
  --c-red-500: #ff0000;
  --c-red-600: #cc0000;
  --c-red-700: #990000;

  --c-rgb: rgb(204, 204, 255);
  --c-rgba: rgb(204, 204, 255, .5);
  --c-hsl: hsl(210, 80%, 60%);
  --c-hsla: hsl(240, 80%, 60%, .3);
  --c-named-black: black;
  --c-named-orange: orange;
}
```

## Install

```sh
npm i shiki-transformer-color-highlight
```

## Usage

Usages for some popular frameworks:

### Shiki

Here is an example of how to use the [transformer](https://shiki.style/guide/transformers) with Shiki:

```ts
import { createHighlighter } from 'shiki'
import { transformerColorHighlight } from 'shiki-transformer-color-highlight'

const shiki = await createHighlighter({
  themes: [/* ... */],
  langs: [/* ... */],
})

const html = shiki.codeToHtml(code, {
  lang: 'css',
  theme: 'nord',
  transformers: [
    transformerColorHighlight() // [!code hl]
  ],
})
```

### VitePress

In VitePress, you can use the transformer in the configuration file:

```ts [.vitepress/config.ts]
import { transformerColorHighlight } from 'shiki-transformer-color-highlight'
import { defineConfig } from 'vitepress'

export default defineConfig({
  markdown: {
    codeTransformers: [
      transformerColorHighlight(), // [!code hl]
    ],
  },
})
```

### Nuxt Content

In Nuxt Content, you can use the transformer by create a `mdc.config.ts` file as follows:

```ts [mdc.config.ts]
import { defineConfig } from '@nuxtjs/mdc/config'
import { transformerColorHighlight } from 'shiki-transformer-color-highlight'

export default defineConfig({
  shiki: {
    transformers: [
      transformerColorHighlight(), // [!code hl]
    ]
  }
})
```

## TODOs

- [x] Detect hex codes
- [x] Detect `rgb()` and `rgba()` functions in CSS
- [x] Detect `hsl()` and `hsla()` functions in CSS
- [x] Detect color names in CSS
