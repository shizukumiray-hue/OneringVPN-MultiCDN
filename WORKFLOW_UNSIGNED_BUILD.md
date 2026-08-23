# Workflow Configuration: Unsigned APK Build

**Date:** 2026-08-23  
**Status:** ✅ CONFIGURED  
**Purpose:** Build unsigned APKs in GitHub Actions CI for local signing

---

## Changes Applied

### Modified File: `.github/workflows/build.yml`

**Changes:**
1. ✅ Disabled keystore decoding step (lines 124-129)
2. ✅ Removed signing parameters from `assembleRelease` command
3. ✅ Added `--no-daemon` flag to Gradle build
4. ✅ Updated artifact names with `-unsigned` suffix
5. ✅ Added warning header explaining unsigned build approach

**Backup Created:** `.github/workflows/build.yml.backup`

---

## What This Does

### Before (Signed in CI):
```yaml
- name: Decode Keystore
  uses: timheuer/base64-to-file@v2.0.0
  id: android_keystore
  with:
    fileName: "android_keystore.jks"
    encodedString: ${{ secrets.APP_KEYSTORE_BASE64 }}

- name: Build APK
  run: |
    ./gradlew assembleRelease \
      -Pandroid.injected.signing.store.file=${{ steps.android_keystore.outputs.filePath }} \
      -Pandroid.injected.signing.store.password=${{ secrets.APP_KEYSTORE_PASSWORD }} \
      -Pandroid.injected.signing.key.alias=${{ secrets.APP_KEYSTORE_ALIAS }} \
      -Pandroid.injected.signing.key.password=${{ secrets.APP_KEY_PASSWORD }}
```

### After (Unsigned, Sign Locally):
```yaml
# DISABLED: Keystore decoding - APKs will be unsigned for local signing
# - name: Decode Keystore
#   uses: timheuer/base64-to-file@v2.0.0
#   ...

- name: Build APK (All Architectures - UNSIGNED)
  run: |
    ./gradlew assembleRelease --no-daemon
```

---

## Security Benefits

✅ **No keystore in GitHub Secrets** - Keystore credentials never stored in cloud  
✅ **Local signing control** - User signs APKs with their own keystore locally  
✅ **Audit trail** - Local signing allows verification before distribution  
✅ **Compliance** - Meets security requirements for credential management  

---

## How to Use

### 1. Trigger Build
Push to `main` branch or run workflow manually:
```bash
git add .github/workflows/build.yml
git commit -m "ci: disable APK signing for local signing workflow"
git push origin main
```

### 2. Download Unsigned APKs
After build completes:
- Go to Actions → Latest workflow run
- Download artifacts: `arm64-v8a-unsigned`, `armeabi-v7a-unsigned`, etc.
- Extract APK files

### 3. Sign Locally
```bash
# Sign with apksigner (Android SDK)
apksigner sign --ks /path/to/keystore.jks \
  --ks-key-alias your-key-alias \
  --out signed-output.apk \
  unsigned-input.apk

# Verify signature
apksigner verify --verbose signed-output.apk
```

**Alternative with jarsigner:**
```bash
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 \
  -keystore /path/to/keystore.jks \
  unsigned-input.apk your-key-alias

# Verify
jarsigner -verify -verbose -certs unsigned-input.apk
```

### 4. Zipalign (Optional but Recommended)
```bash
zipalign -v 4 signed-output.apk signed-output-aligned.apk
```

---

## Artifact Names

Build produces these artifacts:
- `arm64-v8a-unsigned` - 64-bit ARM devices (most modern phones)
- `armeabi-v7a-unsigned` - 32-bit ARM devices (older phones)
- `x86_64-unsigned` - 64-bit Intel/AMD (emulators, some tablets)
- `x86-unsigned` - 32-bit Intel/AMD (older emulators)
- `universal-unsigned` - All architectures (largest file, most compatible)

---

## Build Summary Header

Workflow now displays this at the top:
```yaml
# ⚠️ This workflow builds UNSIGNED APKs for local signing
# APKs are not signed in CI - user will sign locally with their keystore
# This avoids storing keystore credentials in GitHub secrets
# After build, sign locally with: apksigner sign --ks keystore.jks app.apk
```

---

## Testing

Build will:
1. ✅ Compile all source code
2. ✅ Build libv2ray.aar from source (with bug fixes)
3. ✅ Include all native libraries (libhevtun, libv2ray)
4. ✅ Download geo files (geoip.dat, geosite.dat)
5. ✅ Generate unsigned APKs for all architectures
6. ❌ NOT sign APKs (requires local signing)

---

## Rollback

To restore signed builds:
```bash
cd /home/daisy/mayumi/Experimen/golang/github/OneringVPN-MultiCDN
cp .github/workflows/build.yml.backup .github/workflows/build.yml
git add .github/workflows/build.yml
git commit -m "ci: restore signed APK workflow"
git push origin main
```

---

## Related Documentation

- **Bug Fixes Applied:** See commit `0ef67d89` (speed display, certificate fetch)
- **Multi-CDN Implementation:** Working (JSON + SNI format)
- **DPI Evasion:** Phase 2 active
- **App Version:** 2.3.5 (OneringVPN-MultiCDN)

---

## Notes

- Unsigned APKs cannot be installed on devices directly (require signature)
- Use debug builds (`assembleDebug`) for testing without signing
- Production releases MUST be signed before distribution
- Google Play requires app signing by Play (can re-enable signing for Play builds)

---

**Status:** Ready to commit and push ✅
