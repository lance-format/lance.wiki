# How to Release

* If you have not installed `cargo-bump`, run `cargo install cargo-bump` first.

* Run `cargo bump patch` (for patch releases) in **BOTH** `/rust` and `/python` directories.
* Create a new commit and tag it with the new version number

```sh
git commit -m 'Bump to v0.x.x'
git tag -v v0.x.x
```

* Push this to main

```
git push
git push origin v0.x.x
```

* Wait for top of main to be green

* Next create a release:
 1. From Lance repo home, click on "Releases" -> "Draft a new release" -> "Choose a tag"
 2. Choose the newly created tag
 3. Click on "Generate release notes"
 4. Write up some highlights and click on "Publish release"

* Publishing the release should automatically trigger GHA to publish linux (x86), windows (x86), and Mac (x86) wheels to pypi
  * These are Abi compatible from py38 so only one wheel is needed across multiple python versions

* For now, manually do `cargo publish` from `/rust`
* For now, manually upload arm64 Mac wheels (safest to start from clean repo clone and clean venv):

```shell
# from the root directory of the project:
cd `python`

# build the wheel
maturin build -r

# Upload to PyPI
twine upload target/wheels/pylance-*.whl
```