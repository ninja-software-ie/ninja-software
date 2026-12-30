# Ninja Software website

Source for [ninjasoftware.ie](https://ninjasoftware.ie/). Plain HTML, CSS and
jQuery with no build step, served by GitHub Pages from the root of `main`.
Anything merged or pushed to `main` is published.

## Do not delete these files

Nothing on the site links to them, but search engines need them at these exact
locations. Do not delete, rename, move or edit them.

| File | Purpose |
|---|---|
| `google204eec3e98282c99.html` | Google Search Console ownership verification |
| `b60f7f309f584cbfa4b449616a29be5a.txt` | Bing / IndexNow key |
| `CNAME` | Connects the site to the `ninjasoftware.ie` domain |

## Run locally

```sh
python3 -m http.server 8777
```

Then open <http://127.0.0.1:8777/index.html>.

See [CLAUDE.md](CLAUDE.md) for the layout, conventions and known gotchas.
