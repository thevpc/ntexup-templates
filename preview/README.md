# Theme preview deck

`nuts ntexup build-repo` renders this deck once per theme version and writes
`<theme>/<version>/thumbnails/cover.png` (first page) and
`<theme>/<version>/thumbnails/overview.png` (first four pages, 2x2).

It only uses the component API shared by the bundled themes (`cover-slide`,
`content-slide` with `body`/`body2a`/`body2b`, `card`, `kicker`, `stat`, `hint-*`,
`definition`, `theorem`, `thankyou-slide`). A theme with a different API ships its
own deck with the same layout in `<theme>/<version>/preview/`
(`vars.ntx` + `pages/`), which takes precedence over this one.
