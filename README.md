<img src="Assets/sylk-banner.jpg" alt="Sylk, a dark liquid-glass theme for Jellyfin, on a laptop and a phone">

<div align="center">
  <img src="https://img.shields.io/badge/Jellyfin-12.x-f5f5f7?style=flat-square&logo=jellyfin&logoColor=white&labelColor=1c1c1f" alt="Jellyfin 12.x">
</div>

## 🦋 Sylk

A dark liquid-glass theme for Jellyfin v12.x.

Sylk is a single CSS file. It needs no plugins and changes nothing on your server except the Custom CSS field.

<hr>

### 🍿 What you get

- **All your media:** movies, shows, music, books and Live TV
- **The player too:** video controls, now-playing bar, queue and lyrics
- **Title logos** on detail pages instead of plain text
- **Desktop, tablet, phone and TV** layouts
- **Your own logo** in the header, if you want

<hr>

### 📋 Requirements

- Jellyfin Web **12.x**
- The **Dark** theme, with **Settings → Display → Display mode** on **Auto** or **TV**
- A recent browser (see [Browser and client support](#-browser-and-client-support))

<hr>

### 🚀 Install

One line in Jellyfin's Custom CSS loads the theme:

```css
@import url("https://cdn.jsdelivr.net/gh/fransjipane/jellyfin-sylk@main/Theme/Sylk-latest.css");
```

<details>
  <summary><i>For everyone on the server (recommended)</i></summary>

> 1. Go to **Dashboard → Branding**.
> 2. Paste the line into **Custom CSS code** and save.
>
> This also themes the login, server selection and forgot-password pages.

</details>

<details>
  <summary><i>Just for yourself</i></summary>

> 1. Go to **Settings → Display**.
> 2. Paste the line into **Custom CSS code** and save.
>
> Your browser stores this, so repeat it on every browser and device.

</details>

<hr>

### 📸 Previews

<details>
  <summary>🖥️ <i>Desktop and</i> 📱 <i>phone</i></summary>

| Desktop                                                                                                                             | Phone                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| <div align="center"><img src="Previews/desktop-home.jpg" alt="Home on desktop" width="600"><br><strong>Home</strong></div>          | <div align="center"><img src="Previews/phone-home.jpg" alt="Home on a phone" width="200"></div>               |
| <div align="center"><img src="Previews/desktop-movie.jpg" alt="Movie on desktop" width="600"><br><strong>Movie</strong></div>       | <div align="center"><img src="Previews/phone-movie.jpg" alt="Movie on a phone" width="200"></div>             |
| <div align="center"><img src="Previews/desktop-series.jpg" alt="Series on desktop" width="600"><br><strong>Series</strong></div>    | <div align="center"><img src="Previews/phone-series.jpg" alt="Series on a phone" width="200"></div>           |
| <div align="center"><img src="Previews/desktop-season.jpg" alt="Season on desktop" width="600"><br><strong>Season</strong></div>    | <div align="center"><img src="Previews/phone-season.jpg" alt="Season on a phone" width="200"></div>           |
| <div align="center"><img src="Previews/desktop-album.jpg" alt="Album on desktop" width="600"><br><strong>Album</strong></div>       | <div align="center"><img src="Previews/phone-album.jpg" alt="Album on a phone" width="200"></div>             |
| <div align="center"><img src="Previews/desktop-library.jpg" alt="Library on desktop" width="600"><br><strong>Library</strong></div> | <div align="center"><img src="Previews/phone-library.jpg" alt="Library on a phone" width="200"></div>         |
| <div align="center"><img src="Previews/desktop-search.jpg" alt="Search on desktop" width="600"><br><strong>Search</strong></div>    | <div align="center"><img src="Previews/phone-search.jpg" alt="Search on a phone" width="200"></div>           |
| <div align="center"><img src="Previews/desktop-livetv.jpg" alt="Live TV on desktop" width="600"><br><strong>Live TV</strong></div>  | <div align="center"><img src="Previews/phone-livetv.jpg" alt="Live TV on a phone" width="200"></div>          |
| <div align="center"><img src="Previews/desktop-player.jpg" alt="Player on desktop" width="600"><br><strong>Player</strong></div>    | <div align="center"><img src="Previews/phone-player-landscape.jpg" alt="Player on a phone" width="200"></div> |

</details>

<details>
  <summary>📺 <i>TV</i></summary>

| TV                                                                                                              |
| --------------------------------------------------------------------------------------------------------------- |
| <div align="center"><img src="Previews/tv-home.jpg" alt="Home on a TV"><br><strong>Home</strong></div>          |
| <div align="center"><img src="Previews/tv-movie.jpg" alt="Movie on a TV"><br><strong>Movie</strong></div>       |
| <div align="center"><img src="Previews/tv-series.jpg" alt="Series on a TV"><br><strong>Series</strong></div>    |
| <div align="center"><img src="Previews/tv-season.jpg" alt="Season on a TV"><br><strong>Season</strong></div>    |
| <div align="center"><img src="Previews/tv-album.jpg" alt="Album on a TV"><br><strong>Album</strong></div>       |
| <div align="center"><img src="Previews/tv-library.jpg" alt="Library on a TV"><br><strong>Library</strong></div> |
| <div align="center"><img src="Previews/tv-search.jpg" alt="Search on a TV"><br><strong>Search</strong></div>    |
| <div align="center"><img src="Previews/tv-livetv.jpg" alt="Live TV on a TV"><br><strong>Live TV</strong></div>  |
| <div align="center"><img src="Previews/tv-player.jpg" alt="Player on a TV"><br><strong>Player</strong></div>    |

</details>

<hr>

### 📦 Versions

Every version is its own file in [`Theme/`](Theme/). Switch by changing the file name at the end of the `@import` line.

| File               | What it is                                                     |
| ------------------ | -------------------------------------------------------------- |
| `Sylk-latest.css`  | The newest release. Updates automatically.                     |
| `Sylk-vX.Y.Z.css`  | A fixed release, for example `Sylk-v0.1.0.css`. Never changes. |
| `Sylk-nightly.css` | Work in progress. Follows `main` and can break.                |

Changes are listed under [Releases](https://github.com/fransjipane/jellyfin-sylk/releases) and in [CHANGELOG.md](CHANGELOG.md).

<hr>

### 🎨 Customise

Add any of these after the `@import` line:

```css
:root {
  --sylk-logo: url("https://example.com/logo.svg"); /* your own logo, default: the Jellyfin icon */
  --sylk-logo-height: 28px; /* default 1.4rem */
  --sylk-show-server-name: 0; /* 1 = show (default), 0 = hide */
}
```

These only work in the desktop header, not on phones, small tablets or TVs.

<hr>

### 🔌 Plugins

- **Media Bar**: the hero slideshow on the home page is styled
- **Jellyfin Enhanced**: tags on cards are styled
- **Home Screen Sections**: works as is

<hr>

### 🌐 Browser and client support

| Browser      | Minimum | Recommended  |
| ------------ | ------- | ------------ |
| Chrome, Edge | 105     | 125 or newer |
| Firefox      | 121     | 147 or newer |
| Safari       | 16      | 26 or newer  |

Between minimum and recommended everything works, but detail pages show a text title instead of the title logo. Below the minimum, parts of the layout break.

| App                   | Tested version | Works                                                                                 |
| --------------------- | -------------- | ------------------------------------------------------------------------------------- |
| Jellyfin Desktop      | 2.1.0-pre2     | Good. Rows have no arrow buttons: scroll with Shift + mouse wheel                     |
| Jellyfin for iOS      | 1.8.0          | Good                                                                                  |
| Jellyfin for Android  | 2.7.3          | Good                                                                                  |
| Jellyfin Media Player | 1.12.0         | Less good: a simpler version of the theme, because the app runs on Chromium 83 (2020) |

The TV layout is tested in a browser, not on a real TV yet. TVs from before 2024 often have a browser that is too old.

Native apps such as Swiftfin and Jellyfin for Android TV do not load Custom CSS.

<hr>

### 🚧 Limitations

- **Not themed:** the light theme and the **(Legacy)** display modes.
- **Admin dashboard, metadata editor and plugin settings:** Jellyfin loads no Custom CSS here on purpose, so a broken theme can never lock an admin out.
- **Album track lists:** the song that is playing cannot be highlighted; Jellyfin gives that row no class to style.

<hr>

### 🩺 Troubleshooting

<details>
  <summary><i>Nothing changes</i></summary>

> Check that the `@import` line is the first line of the Custom CSS field, then reload with Ctrl+F5.

</details>

<details>
  <summary><i>An update does not show up</i></summary>

> jsDelivr can serve the old `Sylk-latest.css` for a while. Pin a version file if you want to switch right away.

</details>

<details>
  <summary><i>Something looks broken</i></summary>

> Turn Sylk off for yourself with **Settings → Display → Disable server-provided custom CSS code**. If that helps, [open an issue](https://github.com/fransjipane/jellyfin-sylk/issues) with a screenshot and the plugins you use.

</details>

<details>
  <summary><i>Uninstall</i></summary>

> Remove the `@import` line and save.

</details>

<hr>

### 🤝 Contributing

Bug reports, fixes and ideas are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

<hr>

### 💜 Credits

- The floating navigation is inspired by [BetterUI](https://github.com/tromoSM/better-jellyfin-ui).
- A few small details, such as the hover animation on cards, are inspired by [ElegantFin](https://github.com/lscambo13/ElegantFin).
- The Jellyfin icon in the banner comes from [jellyfin-ux](https://github.com/jellyfin/jellyfin-ux), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Sylk is released under the [MIT license](LICENSE).
