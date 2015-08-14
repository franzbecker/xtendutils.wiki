### Initial release process:

* Merge `develop` into `master`
* Switch to `master`
* `./gradlew release`
* `./gradlew bintrayUpload`
* Merge `master` back in `develop`
* Switch to `develop`
* `./gradlew createScmAdapter updateVersion`

### TODO
* configure Travis to perform bintrayUpload
* automate branch switch and merging