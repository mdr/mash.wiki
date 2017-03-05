1. Run `versions = mash.release.prepareBuildSbt` (updates `build.sbt` and calculates version numbers)
2. Edit `CHANGELOG` to add date
3. `git.commit -a "Release $versions.release"`
4. Create executable jar: `sbt assembly` ==> `target/scala-2.12/mash-$VERSION.jar`
5. Create deb package: `sbt debian:packageBin` ==> `target/mash_$VERSION_all.deb`
6. `mash.release.createGithubRelease versions.new`
7. Visit https://github.com/mdr/mash/releases/new, release new version, e.g. `v0.0.5`, adding CHANGELOG contents and artefacts from steps #2 and #3

