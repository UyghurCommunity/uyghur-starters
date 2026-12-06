# Changelog

## 0.2.2

- The four website templates (blog, docs, portfolio, community) draw Uyghur UI outline icons instead of symbol characters: the brand star, forward and back arrows (forward points left in right-to-left text), external-link marks, the pause/play motion toggle, the docs copy button and the portfolio dialog close button.
- Each template now ships only the icons it uses, with the icon MIT license, in `assets/icons/`, so a generated project stays self-contained with no network request or build step. Icons are CSS masks that follow the text colour (`<span class="ic ic-NAME" aria-hidden="true"></span>`); external links get theirs from the `ext` class.
- Card artwork in `data.json` uses an `"icon"` name (for example `"book"`) instead of a `"symbol"` character. Sites made from 0.2.1 templates are not changed.
- Tests check that every template file, icons included, is copied, that each icon class has a bundled SVG, and that the replaced symbol characters do not return.
- The `downloads/*.zip` archives were not regenerated: the repository has no script that builds them.

## 0.2.1

- The README shown on npm now gives `npm install --global @uyghurcommunity/create`; the old note that npm publication was deferred and the release-archive install command are gone.
- The six bundled UI block snapshots are refreshed to Uyghur UI 0.4.1. Their data-table sort indicator, comparison handle, toast dismiss button and keyboard delete key draw the UI package's icons instead of symbol characters; behaviour and file layout are unchanged.
- Landing page: arrows, sparkles, check marks, the copy glyph and the pause/play characters are replaced with Uyghur UI outline icons (copied unchanged into `assets/icons/`). The four templates are unchanged.

## 0.2.0

- Added the offline `--ui` installer for six Uyghur UI blocks and safe new-directory creation.
