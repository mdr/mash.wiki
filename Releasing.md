1. Update `build.sbt` to remove `-SNAPSHOT` from version. Git commit.
2. Create executable jar: `sbt assembly` ==> `target/scala-2.12/mash-$VERSION.jar`
3. Create deb package: `sbt debian:packageBin` ==> `target/mash_$VERSION_all.deb`
4. Visit https://github.com/mdr/mash/releases/new, release new version, e.g. `v0.0.5`, adding CHANGELOG contents and artefacts from steps #2 and #3

