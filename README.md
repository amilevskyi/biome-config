# @amilevskyi/biome-config

Shared [Biome](https://biomejs.dev/) configuration — linting and formatting rules used consistently across the author's projects.

This is a personal tooling package, not tied to any single project.

## Installation

```bash
npm i -D @biomejs/biome @amilevskyi/biome-config
```

`@biomejs/biome` is a peer dependency — install the Biome version you want; this package only declares a minimum compatible version.

## Usage

Create a `biome.json` in your project root:

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "extends": ["@amilevskyi/biome-config"]
}
```

### Overriding a rule

Any rule can be overridden locally on top of the inherited config:

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "extends": ["@amilevskyi/biome-config"],
  "linter": {
    "rules": {
      "style": {
        "noNonNullAssertion": "off"
      }
    }
  }
}
```

## License

[MIT](./LICENSE.md)
