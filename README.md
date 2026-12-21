# Sylk

A frosted-glass theme for Jellyfin Web 12.x: dark surfaces, glass panels and
pearl-white accents instead of Jellyfin blue.

Sylk is a single CSS file. It needs no plugins and changes nothing on your
server except the Custom CSS field.

## Requirements

- Jellyfin Web **12.x** (tested on 12.2)
- The **Modern** layout with the **Dark** theme
- A recent browser (see [Browser support](#browser-support))

Not themed: the TV layout, the Legacy layout, the light theme and the admin
dashboard (see [Limitations](#limitations)).

## Install

Sylk is loaded with an `@import` line in Jellyfin's Custom CSS.

### For everyone on the server (recommended)

1. Go to **Dashboard → Branding**.
2. Paste this into **Custom CSS code** and save:

   ```css
   @import url("https://cdn.jsdelivr.net/gh/fransjipane/jellyfin-sylk@main/Theme/Sylk-latest.css");
   ```

3. Reload the page (Ctrl+F5 / Cmd+Shift+R).

Only this way are the login, server selection and forgot-password pages
themed too, because they load before a user is known.

### Just for yourself

Paste the same line into **Settings → Display → Custom CSS code**. This is
stored in your browser, so you have to repeat it on every browser and device.

## Versions

Every version is its own file in [`Theme/`](Theme/). Switch versions by
changing the file name at the end of the `@import` URL.

| File | What it is |
|---|---|
| `Sylk-latest.css` | The newest release. Updates automatically. |
| `Sylk-vX.Y.Z.css` | A fixed release, for example `Sylk-v0.1.0.css`. Never changes. |
| `Sylk-nightly.css` | Work in progress. Follows `main` and can break. |

Releases and their changes are listed under
[Releases](https://github.com/fransjipane/jellyfin-sylk/releases) and in
[CHANGELOG.md](CHANGELOG.md). Sylk uses [semantic versioning](https://semver.org/):
while the version starts with `0.`, any release may change the look.

After an update, jsDelivr can serve the old `Sylk-latest.css` for a while. Pin a
version file if you want to switch right away.

## Customise

Add any of these after the `@import` line:

```css
:root {
  --sylk-logo: url("https://example.com/logo.svg"); /* your own logo in the header */
  --sylk-logo-height: 28px;                          /* default 1.4rem */
  --sylk-show-server-name: 0;                        /* 1 = show (default), 0 = hide */
}
```

Without `--sylk-logo`, the Jellyfin icon and server name stay as they are.

## Plugins

Sylk styles these plugins when they are installed:

- **Media Bar**: the hero slideshow on the home page
- **Jellyfin Enhanced**: tags on cards (not tested recently)

**Home Screen Sections** needs no special styling and works as is.

Plugins change their markup from time to time. If a plugin looks wrong, please
[open an issue](https://github.com/fransjipane/jellyfin-sylk/issues).

## Browser support

Tested in Chromium (Chrome, Edge). Firefox, Safari and the Jellyfin desktop
and mobile apps are not tested yet.

Sylk uses some new CSS. Where a browser does not support it, that part falls
back to plain Jellyfin; nothing breaks:

| Feature | Without support |
|---|---|
| Title logo on detail pages (`anchor-name`) | the plain text title |
| Glass dropdown menus (`appearance: base-select`) | the browser's own list |
| Custom header logo (`content: url()` on images) | the Jellyfin logo |
| Blur on the home hero while scrolling (`animation-timeline`) | a hard edge |

## Limitations

- **Admin dashboard:** Jellyfin does not load any Custom CSS on the dashboard,
  the metadata editor or plugin settings pages. They keep Jellyfin's own theme.
  This is a choice made by Jellyfin, so a broken theme can never lock an admin
  out of the dashboard.
- **Album track lists:** the song that is playing cannot be highlighted;
  Jellyfin gives that row no class to style.

## Troubleshooting

- **Nothing changes:** check that the `@import` line is the first line of the
  Custom CSS field, then reload with Ctrl+F5.
- **Something looks broken:** turn Sylk off for yourself with **Settings →
  Display → Disable server-provided custom CSS code**, and
  [open an issue](https://github.com/fransjipane/jellyfin-sylk/issues) with a
  screenshot.
- **Uninstall:** remove the `@import` line and save.

## Contributing

Bug reports, fixes and ideas are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
