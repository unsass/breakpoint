# @unsass/breakpoint

[![npm version](https://img.shields.io/npm/v/@unsass/breakpoint?style=flat-square)](https://www.npmjs.com/package/@unsass/breakpoint)
[![npm downloads](https://img.shields.io/npm/dm/@unsass/breakpoint?style=flat-square)](https://www.npmjs.com/package/@unsass/breakpoint)
[![License](https://img.shields.io/npm/l/@unsass/breakpoint?style=flat-square)](https://github.com/unsass/breakpoint/blob/main/LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-unsass.dev-blue?style=flat-square)](https://unsass.dev/breakpoint/getting-started)

[![@unsass/breakpoint](https://raw.githubusercontent.com/unsass/breakpoint/main/.github/banner.svg)](https://unsass.dev/breakpoint/getting-started)

A Sass toolkit for managing responsive breakpoints. Define named breakpoints centrally and apply them with
concise, composable mixins so media-query logic stays readable and consistent.

## Installation

```shell
npm install @unsass/breakpoint
```

Requires Dart Sass `>= 1.95.0`.

## Usage

```scss
@use "@unsass/breakpoint";

.foo {
    @include breakpoint.up("lg") {
        color: darkcyan;
    }
}
```

```css
@media (min-width: 960px) {
    .foo {
        color: darkcyan;
    }
}
```

## Configuration

Override, extend or replace the default tokens (`xs` to `2xl`) on import:

```scss
@use "@unsass/breakpoint" with (
    $screens: (
        "3xl": 1920px
    )
);
```

See [Configuration](https://unsass.dev/breakpoint/configuration) for every option.

## API

### Mixins

| Mixin | Description |
|---|---|
| [`up($token)`](https://unsass.dev/breakpoint/mixins#up-token) | Styles from the token width and up (`min-width`). |
| [`down($token)`](https://unsass.dev/breakpoint/mixins#down-token) | Styles below the token width (`max-width`). |
| [`only($token)`](https://unsass.dev/breakpoint/mixins#only-token) | Styles within the token range, up to the next token. |
| [`between($min, $max)`](https://unsass.dev/breakpoint/mixins#between-min-max) | Styles between two tokens. |
| [`config($screens, $reset)`](https://unsass.dev/breakpoint/mixins#config-screens-reset) | Updates the tokens at runtime. |

### Functions

| Function | Description |
|---|---|
| [`get-value($token)`](https://unsass.dev/breakpoint/functions#get-value-token) | Width of a token. |
| [`get-next($value)`](https://unsass.dev/breakpoint/functions#get-next-value) | Token that follows the given one. |
| [`get-prev($value)`](https://unsass.dev/breakpoint/functions#get-prev-value) | Token that precedes the given one. |
| [`get-screens($exclude...)`](https://unsass.dev/breakpoint/functions#get-screens-exclude) | Map of the configured tokens. |

## Documentation

Full reference, examples and best practices on **[unsass.dev](https://unsass.dev/breakpoint/getting-started)**.

## License

[MIT](https://github.com/unsass/breakpoint/blob/main/LICENSE.md)
