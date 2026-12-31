# @archmax-ai/starlight-theme

The archmax brand theme for [Astro Starlight](https://starlight.astro.build) documentation sites: the mark, brand tokens, Geist and Geist Mono, borderless surfaces on mist, the home page's hero, and the archmax footer. One plugin entry gives a Starlight site the look of the archmax application: the primary identity of the CI, in ink, lavender and coral. The secondary one, in dark green and honey, belongs to the website [archmax.ai](https://archmax.ai) alone.

## Install

The package is installed straight from this repository, pinned to a release tag. It is not published to npm.

```bash
npm install github:archmax-ai/starlight-theme#v0.2.0
# or
pnpm add github:archmax-ai/starlight-theme#v0.2.0
```

Peer dependencies: `@astrojs/starlight ^0.42` and `astro ^7`. There is no build step: the plugin entry is plain JavaScript and the components, styles, and fonts ship as source.

## Use

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import starlight from "@astrojs/starlight";
import { archmaxTheme } from "@archmax-ai/starlight-theme";

export default defineConfig({
  integrations: [
    starlight({
      title: "My product",
      plugins: [
        archmaxTheme({
          product: "my-product",
          links: { github: "https://github.com/archmax-ai/my-product" },
        }),
      ],
    }),
  ],
});
```

The header shows the archmax mark and wordmark; a site that sets Starlight's `logo` shows that instead. `components/ArchmaxMark.astro` draws the mark on its own.

Remove any `customCss` or `components` entries the theme now provides. Anything you keep is loaded after the theme, so your rules win, and a component slot you set yourself is never overwritten.

## Options

| Option | Default | Purpose |
| --- | --- | --- |
| `product` | none | Product name next to the archmax wordmark in the header and footer |
| `version` | `APP_VERSION` env, then `"dev"` | Text of the version badge in the header |
| `tagline` | the website's tagline | Line under the wordmark in the footer |
| `links.website` | `https://archmax.ai` | Header link and footer link |
| `links.github` | Starlight `social` GitHub entry | Footer link |
| `links.imprint` | `https://archmax.ai/imprint` | Footer legal link |
| `links.privacy` | `https://archmax.ai/privacy` | Footer legal link |
| `copyrightHolder` | `"archmax"` | Name in the footer copyright line |

## Landing page hero

Pages with `template: splash` and a `hero` block render the hero, on light butter in the light theme and on ink with the mark cut large in the dark one:

```yaml
hero:
  tagline: Documentation            # monospace line above the title
  title: Agents that follow your process.
  actions:
    - text: Get Started
      link: /getting-started/
      icon: right-arrow
      variant: primary              # ink pill (light), white pill (dark)
    - text: GitHub
      link: https://github.com/archmax-ai/my-product
      icon: external
      variant: minimal              # quiet pill: white (light), translucent (dark)
```

The page `description` becomes the hero subtitle.

Two utility classes ship with the theme for landing pages: `.screenshot-grid` (a grid of `<figure>` elements on card surfaces) and `.steps-strip` (a numbered `<ol>` of linked cards).

## How the CSS is layered

- `brand/tokens.css`: the archmax design tokens, with the names and values of the application (`apps/frontend/src/globals.css` in `archmax-ai/automation`). No Starlight selectors, so it can be used on its own: `import "@archmax-ai/starlight-theme/brand/tokens.css"`.
  - The semantic colours, as HSL triplets (`--background`, `--foreground`, `--card`, `--border`, `--primary`, `--accent`, `--ring`, ...).
  - What lies on a surface, which is white on mist and mist on white: `--secondary` (a chosen tab, the current row), `--field` (what a person fills in) and `--muted` (a chip, a code span).
  - The palette by the names of the brand board (`--ci-ink`, `--ci-lavender`, `--ci-coral`, `--ci-honey`, ...), the corners (`--radius`, `--radius-card`, `--radius-dialog`), the heading type, the mark's colours and the Geist font faces.
- `styles/starlight.css`: maps every Starlight `--sl-*` variable onto the brand tokens.
- `styles/components.css`: Starlight chrome (sidebar, header, search, tabs, tables, cards, pagination, asides, code, gallery, steps).

To change a brand value, edit `brand/tokens.css` only. Everything else derives from it.

### Moving from 0.1

0.2 replaces the numbered palette (`--ci-1` to `--ci-7`) with named colours and drops the gradient stops (`--gradient-1` to `--gradient-7`): the CI has no gradient. The other tokens keep their names and take new values.

## Development

```bash
npm install
npm run typecheck
npm test
```

Releases are Git tags following semver (`v0.2.0`). Bump `version` in `package.json`, tag the commit, push the tag, then bump the pinned tag in each consuming site. The `@astrojs/starlight` peer range is widened only after the theme's selectors have been checked against the new Starlight version.

## License

MIT
