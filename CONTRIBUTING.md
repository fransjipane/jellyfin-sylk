# Contributing to Sylk

Thanks for helping. Bug reports, fixes and ideas are all welcome.

## Reporting a problem

[Open an issue](https://github.com/fransjipane/jellyfin-sylk/issues/new/choose)
and pick a template. Always include:

- the Sylk version (the file name in your `@import`)
- the Jellyfin version, and the browser or app you use
- the plugins you have installed, because many layout problems come from them
- a screenshot

For bigger changes (a new layout, a different colour scheme, new behaviour),
open an issue first so we can agree on the direction before you build it.

## Working on the theme

The theme is a single file: [`Theme/Sylk-nightly.css`](Theme/Sylk-nightly.css).
Only edit that file. The versioned files (`Sylk-vX.Y.Z.css`, `Sylk-latest.css`)
are made at release time and are never edited by hand.

### Try your changes live

1. Serve the repo locally, with CORS and without caching:

   ```sh
   pnpm dlx http-server . -p 5500 --cors -c-1
   ```

2. In Jellyfin, open **Settings → Display → Custom CSS code** and add:

   ```css
   @import url("http://<your-computer-ip>:5500/Theme/Sylk-nightly.css");
   ```

   Also tick **Disable server-provided custom CSS code** if your server
   already loads a theme.

3. Reload Jellyfin after every change.

Open Jellyfin over `http://`, not `https://`: a browser blocks an `http://`
import on an `https://` page.

### How the file is organised

The file is split into numbered sections (tokens, base, glass layers, controls,
pages, player, cards, fallbacks, TV layout). Put a new rule in the section it belongs to.

- **Colours and sizes come from the tokens** in section 1 (`--sylk-*`), and
  Jellyfin's own `--jf-palette-*` variables are set from them. Reuse a token
  before you add a new colour.
- **Start component rules with `body`.** Jellyfin's MUI components get their
  styles at runtime; the extra `body` makes Sylk's rule win without
  `!important`.
- **`!important` only when nothing else works**, for example to beat an inline
  style. Add a short comment saying why.
- **Comments explain why, not what.** Section labels, plugin dependencies and
  Jellyfin quirks are worth a comment; restating the selector is not.
- **Respond to width, not to Jellyfin's `layout-*` classes.** Use media
  queries so the theme works the same in every layout setting. Only the TV
  layout has its own rules (section 9).
- **New CSS needs a fallback.** If you use a feature that not every browser
  supports, make sure the page still works without it (see section 8).

### Before you open a pull request

- Lint and format your change. The scripts for both are in `package.json`.
- Check your change on a desktop width and on a phone width (your browser's
  device mode is fine). For the TV layout, set **Settings → Display → Display
  mode** to **TV**.
- Check hover, keyboard focus and the open state of what you changed: no
  Jellyfin blue (`#00a4dc`) should be left. The blue keyboard focus ring is
  intended; on TV it is pearl.
- Add before and after screenshots to the pull request.
- If your change touches a plugin (Media Bar, Jellyfin Enhanced), say which
  plugin version you tested with.

## Commits

One fix or feature per commit, with a one-line message in
[Conventional Commits](https://www.conventionalcommits.org/) style:

```
fix: pearl played button on card overlays
feat: glass volume popup
docs: explain the custom logo variables
```

## Releases (maintainers)

1. Update [CHANGELOG.md](CHANGELOG.md): move the items under *Unreleased* to
   a new version heading.
2. Copy `Theme/Sylk-nightly.css` to `Theme/Sylk-vX.Y.Z.css` and to
   `Theme/Sylk-latest.css`, and change the *Nightly build* line at the top.
3. Commit as `chore(release): vX.Y.Z`, tag `vX.Y.Z` and push the tag.
4. Create the GitHub release: `gh release create vX.Y.Z --notes-file <notes>`.
5. Clear the jsDelivr cache for the latest file:
   `https://purge.jsdelivr.net/gh/fransjipane/jellyfin-sylk@main/Theme/Sylk-latest.css`
