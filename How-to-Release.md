# How to Release

* Run `cargo bump patch` (for patch releases) in both /rust and /python directories.
* Create a new commit and tag it with the new version number
* Push this to main
* Manually trigger the "Create release commit" GHA using default input values <br>
  This should create a new tag (<vM.m.p>). 

* Create a release:
 1. From Lance repo home, click on "Releases" -> "Draft a new release" -> "Choose a tag"
 2. Choose the newly created tag
 3. Click on "Generate release notes"
 4. Write up some highlights and click on "Publish release"

* Publishing the release should automatically trigger 2 additional GHA:
  * Publishing linux and intel mac wheels to pypi (6 total)
  * Add bumpversion to main to bump to <vM.m.(p+1).dev0>

* For now, needs to manually upload M1/M2 wheels (and we don't have windows support yet)

```shell
# In the root directory of the project.
cd /path/to/lance
. ./venv/bin/activate
python -m cibuildwheel --platform macos python

# Upload to PyPI
cd wheelhouse
twine upload *.whl
```