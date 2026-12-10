# F-Droid

Liquid LSD is published on F-Droid as a **reproducible build**: F-Droid builds each tagged release from source and
compares it with our signed `liquid-lsd-vX.Y.Z.apk` on the GitHub release. If they are identical apart from the
signature, F-Droid ships **our** signed APK, so F-Droid and GitHub installs update each other without a key mismatch.
(Same setup as SPAZ Radio; see spazradio's `docs/fdroid/`.)

- `lsd.liquid.yml` is the metadata file that lives in fdroiddata as `metadata/lsd.liquid.yml`. This copy is the
  source for the merge request; after the merge, the fdroiddata copy is the live one (the checkupdates bot edits it
  there).
- `scripts/fdroid_check.sh [versionCode]` runs F-Droid's own build in its buildserver container (podman) and checks
  the result against the GitHub APK. It builds from GitHub, so push the tag and upload the APK first. About 10 minutes.
- Store text, icon, screenshots and changelogs come from `fastlane/metadata/android/en-US/`.
- Signing key: `~/.config/liquid-lsd/lsd-liquid-release.jks`, SHA-256
  `50e9d7c9…8011` (`AllowedAPKSigningKeys`). Losing it means F-Droid users must uninstall to update.

## Releasing (each version)

1. Write `fastlane/metadata/android/en-US/changelogs/<next versionCode>.txt` (plain text, under 500 characters) and
   commit it.
2. `scripts/release.sh X.Y.Z [notes.md]`. It commits the version bump, tags `vX.Y.Z`, then builds the APK from that
   clean tagged commit and refuses to publish if the APK names another commit. AGP bakes the commit hash into the APK
   (`META-INF/version-control-info.textproto`), so a build from another commit or a dirty tree never matches.
   Tags must be plain `vX.Y.Z`; anything else is ignored by F-Droid.
3. Optional but cheap insurance: `scripts/fdroid_check.sh <versionCode>`.
4. Nothing to do on F-Droid: the checkupdates bot sees the tag, adds the build, and F-Droid publishes within a few days.

Never replace an asset on an existing release: if a release is wrong, ship a new version.

## If F-Droid reports a mismatch

The bot disables a build that does not match. Run `scripts/fdroid_check.sh <versionCode>`, then compare
`build/fdroid-check/tmp/lsd.liquid_<versionCode>.apk` (F-Droid's unsigned build) with the GitHub APK, e.g. with
`diffoscope`. Fix the cause and release a new version.

## First submission (once)

v0.1.0 and v0.1.1 were built before the release commit and embed the wrong commit hash, so the first F-Droid build is
the first release made with the fixed `scripts/release.sh`.

1. Release it, put its tag commit into the `Builds:` entry here, run `scripts/fdroid_check.sh`.
2. In the fdroiddata fork (greenjon23/fdroiddata): branch `lsd.liquid` from `master`, copy `lsd.liquid.yml` to
   `metadata/`, commit as `New app: lsd.liquid`, push.
3. Open a merge request against `fdroid/fdroiddata` `master`, title "New app: Liquid LSD", "App inclusion" template,
   with a note that the author submits it, it is a reproducible build (checked locally with `fdroid build` in
   `fdroidserver:buildserver-trixie`), and store metadata is in fastlane in the repo.
4. The MR pipeline's "fdroid build" job repeats the check. Answer reviewer comments on the MR.
