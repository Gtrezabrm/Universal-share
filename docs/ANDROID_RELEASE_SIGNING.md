# Android release signing

Universal Share keeps one Android application ID (`com.gtrezabrm.universalshare`) so later APK releases can update earlier installations. Every installable release must use the same private signing key. Do not commit the keystore or passwords to this repository, and do not send them in chat.

## Create the signing key

Run this once in a trusted terminal (a GitHub Codespace terminal also works):

```bash
keytool -genkeypair -v \
  -keystore universal-share-release.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias universal-share
```

Keep the keystore and its passwords backed up securely. Losing the key means Android will not accept future APKs as updates to existing installations.

Create a file named `key.properties` (replace the placeholders locally; never commit this file):

```properties
storePassword=YOUR_STORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=universal-share
storeFile=../../secrets/android-keystore.jks
```

Base64-encode both files without line wrapping:

```bash
base64 -w 0 universal-share-release.jks
base64 -w 0 key.properties
```

In GitHub, open **Settings → Secrets and variables → Actions** and add these repository secrets:

- `ANDROID_KEY_STORE`: the Base64 output for the JKS file.
- `ANDROID_KEY_PROPERTIES`: the Base64 output for `key.properties`.

The Android Actions workflow reads these secrets and signs every test/release APK with the same key. Do not rotate this key after installing the first build.
