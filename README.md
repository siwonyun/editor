# editor

[siwonyun.github.io/editor](https://siwonyun.github.io/editor/) — write a note for
[siwonyun.github.io](https://github.com/siwonyun/siwonyun.github.io), preview it as it will look on the
site, then download the `.md` and commit it there. Drafts stay in the browser.

Static files, no build step. The preview reads the site's own published files:

| from the site | used for |
|---|---|
| `/assets/css/style.css`, `latex-extras.css`, `site.css` | making the preview look like a real page |
| `/assets/js/site.js` | theme menu, `window.initSidenotes`, `window.headingText` |
| the bar at the top of `/` | the bar at the top of the editor |
| `/assets/site-index.json` | link search, named `nav:` bars |

Renaming any of these in the site breaks the preview here.

## Examples

The notes in the `example…` menu are in `examples/`; `starter` is also what a new note begins as. Edit
the markdown between `/*` and `*/`. They are `.js` because a browser will not let a page opened from
disk read a `.md` file. To add one, add its `<script>` and its `<option>` to `index.html`.

## Local preview

Open `index.html` in a browser. No server needed.

It uses the site as published, so a change to the site's styles shows up here once it is deployed.
Drafts written this way are kept apart from the ones at `/editor/`.
