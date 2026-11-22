# OOTRR nightly web

The web version of [OOTRR](https://github.com/ootrando/ootrr), built from the `nightly` branch: https://ootrando.github.io/nightly/

**Nightly builds are untested.** They can have bugs that break a seed or a save, so back up your saves first. For something stable, use https://ootrando.github.io/ootrr/ instead. Report bugs in the nightly bug reports forum on the OOTRR Discord, with the version shown on the page.

Like the stable site, it runs entirely in your browser. Nothing is uploaded and the site holds no game data.

## How this repo works

Nothing is developed here. Every hour `.github/workflows/site.yml` checks the `nightly` branch of ootrando/ootrr. When it has moved, the workflow builds the web version from it (`cargo build --target wasm32-wasip1` and `site/make.mjs`, as the stable site does), stamps a nightly version, and deploys it to GitHub Pages. `built-from.txt` on the site names the commit it was built from.
