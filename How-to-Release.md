# How to Release

* Manually trigger the "Create release commit" GHA using default input values
* Create a release (From Lance repo home, click on "Releases" -> "Draft a new release" -> "Choose a tag" -> "v0.1.2" -> "Generate release notes" -> write up highlights -> "Publish release")
* Publishing the release should automatically trigger 2 additional GHA:
  *  Publishing linux and intel mac wheels to pypi (6 total)
  * add bumpversion to main to bump to v0.1.3.dev0