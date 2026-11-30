# GTM OS brand files

Copied unchanged from the GTM OS repository's brand folder. They identify the GTM OS project in this repository's docs.

| File | Use |
| --- | --- |
| `lockup-on-light-640.png` | Full colour lockup (orange G, ink "tm."), for light themes |
| `lockup-on-dark-640.png` | The same with a white "tm.", for dark themes |

Show them with a `<picture>` element so GitHub picks the right one for the reader's theme (see the top of [README.md](../../../README.md)). The repository's social preview, `.github/social-preview.png` (1280x640), is built from `lockup-on-light-640.png`.
