# Thanksgiving 2027 photo gallery

Built with [Declare](https://github.com/davidtemkin/declarelang).

- `gallery.declare` holds the source. List each photo in its `photos` Dataset.
- `photos/` holds the original images.
- `docs/` holds the built site, which GitHub Pages serves from `main` / `/docs`.

## Updating
```
# 1. copy images into photos/ and list them in gallery.declare
# 2. rebuild (declarelang is cloned at ~/Documents/Documents/declarelang)
rm -rf docs
npx --prefix ~/Documents/Documents/declarelang declarec "$PWD/gallery.declare" -o "$PWD/docs"
# 3. publish
git add -A && git commit -m "Update gallery" && git push
```
