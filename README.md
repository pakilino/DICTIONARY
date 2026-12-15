# English Dictionary — recovery project

This repository is being reconstructed from the owner's `English_901.zip` backup.

## Recovery source

The backup is an APKTool-decoded Android package (not the original Android Studio source). It contains:
- `AndroidManifest.xml` and `apktool.yml`
- `smali/` application and library bytecode
- `res/` Android resources
- `assets/` dictionary data and help files

The original archive is approximately 61 MB. Place the extracted `English_901/` directory at the repository root before running the Android build workflow. Do not commit the ZIP in place of the extracted directory: the workflow builds the decoded package with APKTool.

## Build

GitHub Actions workflow **Build recovered Android APK** rebuilds `English_901/` using APKTool, aligns it, signs it with a temporary debug key, and uploads the APK as a workflow artifact.

The debug signature is for testing only. It will not update-install over the original app unless the original signing key is available.

## Pronunciation

The recovered app already contains parsing for Wiktionary pronunciation fields including `iPA`, `iPA-lite`, `iPAchar`, and `audio-IPA`. This is evidence of existing IPA rendering support in the recovered code; coverage depends on the dictionary entries themselves. Android Text-to-Speech is a separate audio pronunciation feature.

## Important

This is a recovery workspace. Do not assume the rebuild is successful until the Actions workflow completes and the APK is tested on a device. Preserve the original backup unchanged.
