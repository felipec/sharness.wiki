Steps to make a release:

* Run `make doc` (you'll need [tomdoc.sh](https://github.com/tests-always-included/tomdoc.sh))
* Update the `CHANGELOG.md`
* Update GitHub Pages' branch (`gh-pages`)
* Bump `SHARNESS_VERSION`
* Sign the tag: `git tag -s -m 'Release 1.x' v1.x`
* Make a GitHub Release in: [releases/new](https://github.com/felipec/sharness/releases/new)