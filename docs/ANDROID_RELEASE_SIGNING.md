# Android test and release signing

The current personal-test workflow creates one persistent Android test keystore on its first run and stores its Base64 form in `.github/test-signing/universal-share-test.jks.b64`.

**Important:** this repository is public. Anyone can obtain this test key and produce an APK signed with the same identity. This is acceptable only for private experimentation on devices you control. Do not use this key for a public release, sensitive distribution, or an app users should trust. Anyone with the key can publish a look-alike update that Android will accept as signed by the same certificate.

The workflow reuses the same key on every later run, so APKs from this workflow retain the same signing identity. The build number increases with the GitHub Actions run number. Keep the application ID `com.gtrezabrm.universalshare` unchanged.

If you later want a real release, create a new private keystore, store it outside the public repository, configure it through protected GitHub Actions secrets, and distribute that as a separate signing transition before relying on public updates. Do not simply replace the test key on devices that already installed the test APK: Android will reject the update. Back up the test APK and understand that uninstalling it may be necessary if you intentionally switch signing identities.

## Workflow behavior

On the first run, GitHub Actions creates the test key, commits its Base64-encoded keystore to the current branch, then signs the APKs with it. Subsequent runs restore that same key and build new APKs. The workflow needs repository Actions permission to write contents so it can commit the initial key.
