# Cyberpunk

A dark theme pack for [Cojudge](https://github.com/cojudge/cojudge): acid yellow,
hot pink and teal on deep violet-black, with a matching code-editor theme.

## Install

```bash
cojudge plugin install cojudge/theme-cyberpunk
```

Or pick it in Cojudge's **Explore** tab (Plugins → Explore → Themes).

Then choose **Cyberpunk** in the theme menu (or on the Plugins page, "Use theme").
No restart is needed.

## Files

- `cojudge-plugin.json` — manifest, `kind: "theme"`
- `theme.json` — palette variables plus the Monaco theme

`theme.json` is data only. Nothing here is executable, and values are
validated by Cojudge before they reach the page.

## Make your own

Copy this repo, change `id`, `name` and the colours. See
[`docs/PLUGINS.md`](https://github.com/cojudge/cojudge/blob/main/docs/PLUGINS.md#theme-plugins)
for the variable list and the editor theme format.

## License

MIT — see [LICENSE](LICENSE).
