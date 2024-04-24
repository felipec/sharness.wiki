Steps to make a release:

* Run `make doc` (you'll need [tomdoc.sh](https://github.com/tests-always-included/tomdoc.sh))
* Update the `CHANGELOG.md`
* Update GitHub Pages' branch (`gh-pages`)
* Bump `SHARNESS_VERSION`
* Sign the tag: `git tag -s -m 'Release 1.x' v1.x`
* Verify the tarball of the tag and do `gpg --armor --detach-sign v1.x.tar.gz`
* Make a GitHub Release in: [releases/new](https://github.com/felipec/sharness/releases/new)
* Write an announcement to the Git mailing list [example](https://lore.kernel.org/git/CAMP44s3qa_CoM_4--UmwYQTgO-5dHh6=jogH-rxF7OXEWr53Lw@mail.gmail.com/).