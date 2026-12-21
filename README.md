<p align="center">
    <img src="https://github.com/rose-pine/rose-pine-theme/raw/main/assets/icon.png" width="80" />
    <h2 align="center">Rosé Pine for T3 Code</h2>
</p>

<p align="center">All natural pine, faux fur and a bit of soho vibes for <a href="https://github.com/pingdotgg/t3code">T3 Code</a></p>

## Variants

- `dist/rose-pine.json` — **Rosé Pine** (dark, `#191724`)
- `dist/rose-pine-moon.json` — **Rosé Pine Moon** (dark, `#232136`)
- `dist/rose-pine-dawn.json` — **Rosé Pine Dawn** (light, `#faf4ed`, calibrated high-contrast ink & Pine accent)
- `dist/rose-pine-adaptive.json` — **Adaptive** (automatically switches between **Rosé Pine Dawn** in light mode and **Rosé Pine Moon** in dark mode)

## Usage

Publish and activate the adaptive Dawn/Moon theme on any T3 Code host (macOS, Linux, Windows):

```sh
t3 theme set --id rose-pine dist/rose-pine-adaptive.json
```

Or install individual variants:

```sh
t3 theme set --id rose-pine-dawn dist/rose-pine-dawn.json
t3 theme set --id rose-pine-moon dist/rose-pine-moon.json
t3 theme set --id rose-pine-main dist/rose-pine.json
```

## Thanks to

- [noahhhi](https://github.com/noahhhi)
- [Rosé Pine](https://rosepinetheme.com)

## Contributing

<!-- BLOOM_BUILD_START -->
This theme follows the [Rosé Pine template](https://github.com/rose-pine/rose-pine-template) and [bloom](https://github.com/rose-pine/rose-pine-bloom) conventions:

```sh
bloom build template.json --output dist --prefix $ --format hex
```
<!-- BLOOM_BUILD_END -->

## License

Independent original contributions by noahhhi are covered by [MITNC-1.0](LICENSE). The Rosé Pine template, palette/tokens, and upstream-derived theme material remain under [Rosé Pine’s original MIT license](LICENSES/Rose-Pine-MIT.txt).
