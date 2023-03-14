### `include`

Optional list of glob patterns to select component exhibit files. This is relative to where the config file is. If defined, this must contain at least one entry.

Default: `["./**/*.exh.ts", "./**/*.exh.tsx"]`

### `exclude`

Optional list of glob patterns to ignore component exhibit files. This is relative to where the config file is.

Default: `[]`

### `watch`

Optional list of glob patterns to select files/dirs to watch for changes in order to live-reload the exhibitor site. This is relative to where the config file is. If defined, this must contain at least one entry.

Default: `["./**/*"]`

### `site.title`

Optional title for the browser page of the site.

Default: `"Exhibitor"`

### `site.host`

The host the site will be binded to.

Default: `"localhost"`

### `site.port`

The port the site will be binded to.

Default: `4001`

### `rootStyles`

Optional path or paths to a CSS or SCSS stylesheet to include as a root style. This is useful for defining styles shared by all components, i.e. icon/style libraries like font-awesome, muicons, bootstrap, or your own.

Default: `undefined` (no root styles)

Example: `"./assets/scss/index.scss"`, `["./assets/scss/index.scss", "./assets/fontawesome/icons.scss"]`

### `rootStyle`

**Note: Deprecated - Use `rootStyles` instead**

Optional path to a CSS or SCSS stylesheet to include as a root style. This is useful for defining styles shared by all components, i.e. icon/style libraries like font-awesome, muicons, bootstrap, or your own.

Default: `undefined` (no root style)

### `verbose`

Enables/disables verbose output for Exhibitor CLI.

Default: `false`

### `esbuildConfig`

[esbuild options](https://esbuild.github.io/api) to supply to esbuild for building your component library. This is useful if your component library requires [plugins](https://esbuild.github.io/plugins/) or [loaders](https://esbuild.github.io/content-types/) to be built. Note that some options are excluded such as `format`, since these must be set internally by Exhibitor.

Along with esbuild's default handling of .js, .jsx, .ts, .tsx, and .css files, Exhibitor by default extends esbuild to handle some common scenarios such as a [file loader](https://esbuild.github.io/content-types/#external-file) for font files (.ttf, .woff, .woff2), and a [plugin](https://github.com/glromeo/esbuild-sass-plugin) to handle SCSS/SASS stylesheets.

This configuration option allows you to extend or completely override Exhibitor's use of esbuild for your component library.

### Complete Example (JSON)

```json
{
  "$schema": "https://raw.githubusercontent.com/samhuk/exhibitor/master/src/common/config/schema.json",
  "include": ["./src/**/*.exh.ts"],
  "watch": ["./src/**/*"],
  "site": {
    "host": "localhost"
    "port": 4001,
    "title": "My Component Library"
  },
  "rootStyles": ["./assets/scss/index.scss"],
  "verbose": true
}
```