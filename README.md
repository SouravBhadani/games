# SKYR Game Center

A collection of browser-based strategy games.

## Published website

https://souravbhadani.github.io/games/

## Source and deployment

The source remains in this public repository because GitHub Pages on GitHub Free
requires a public repository. The Pages deployment workflow builds a separate
`dist/` artifact and minifies HTML, inline CSS, and inline JavaScript before
publishing. The original source remains available in the repository history;
minification is a deterrent to casual copying, not encryption or complete
source-code protection.

## Copyright

Copyright (c) 2026 Sourav Bhadani. All rights reserved. See [LICENSE](./LICENSE).
The public website is provided for personal gameplay; source code and original
designs may not be copied or redistributed without written permission.

## Deployment setup (one-time)

In **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**.
After that, pushes to `main` automatically build and deploy the minified site.
