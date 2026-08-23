# ✅ APK Signing Disabled - Unsigned Build Workflow Active

**Date:** 2026-08-23  
**Commit:** `6709375`  
**Status:** PUSHED TO MAIN ✅  

---

## What Was Done

### 1. Workflow Modified: `.github/workflows/build.yml`

**Changes Applied:**
- ✅ Disabled keystore decoding step (commented out)
- ✅ Removed all signing parameters from `assembleRelease`
- ✅ Updated build step name to "Build APK (All Architectures - UNSIGNED)"
- ✅ Changed artifact names: `arm64-v8a-unsigned`, `armeabi-v7a-unsigned`, etc.
- ✅ Added warning header explaining unsigned build approach
- ✅ Added `--no-daemon` flag to Gradle command

**Backup Created:** `.github/workflows/build.yml.backup`

### 2. Documentation Created

**File:** `WORKFLOW_UNSIGNED_BUILD.md`
- Complete guide on unsigned build workflow
- Local signing instructions with `apksigner` and `jarsigner`
- Security benefits explanation
- Rollback instructions

---

## Build Flow Now

```
┌─────────────────────────────────────────────────────────────┐
│ GitHub Actions CI (UNSIGNED BUILD)                          │
├─────────────────────────────────────────────────────────────┤
│ 1. Checkout code + submodules                               │
│ 2. Setup Android SDK + NDK                                  │
│ 3. Build libhevtun (native library)                         │
│ 4. Build libv2ray.aar from source (bug fixes included)      │
│ 5. Download geo files (geoip.dat, geosite.dat)              │
│ 6. Build unsigned APKs: ./gradlew assembleRelease           │
│ 7. Rename APKs: OneringVPN-MultiCDN_v2.3.5-multicdn_*.apk   │
│ 8. Upload artifacts: arm64-v8a-unsigned, armeabi-v7a, etc.  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ LOCAL SIGNING (User's Machine)                              │
├─────────────────────────────────────────────────────────────┤
│ 1. Download unsigned APKs from GitHub Actions artifacts     │
│ 2. Sign with local keystore:                                │
│    apksigner sign --ks keystore.jks --out signed.apk \      │
│      unsigned.apk                                            │
│ 3. Verify signature: apksigner verify signed.apk            │
│ 4. (Optional) Zipalign: zipalign -v 4 signed.apk final.apk  │
│ 5. Distribute signed APK                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Security Improvements

| Before | After |
|--------|-------|
| 🔴 Keystore in GitHub Secrets | ✅ No keystore in cloud |
| 🔴 Signing happens in CI | ✅ Signing happens locally |
| 🔴 `APP_KEYSTORE_BASE64` secret needed | ✅ No secrets needed |
| 🔴 `APP_KEYSTORE_PASSWORD` secret needed | ✅ Keystore stays on local machine |
| 🔴 `APP_KEYSTORE_ALIAS` secret needed | ✅ Better audit trail |
| 🔴 `APP_KEY_PASSWORD` secret needed | ✅ Compliance friendly |

**Result:** Zero keystore credentials stored in GitHub Secrets ✅

---

## Next Build Expectations

When the workflow runs (triggered by this push):

**Build Steps:**
1. ✅ Checkout code successfully
2. ✅ Setup Android SDK 37.0 + NDK 29.0.14206865
3. ✅ Build or restore cached libhevtun
4. ✅ Build libv2ray.aar from source (includes bug fixes for speed display + cert fetch)
5. ✅ Download geo files
6. ✅ Build unsigned APKs (5 architectures)
7. ✅ Upload artifacts with `-unsigned` suffix

**Expected Artifacts:**
- `arm64-v8a-unsigned/OneringVPN-MultiCDN_v2.3.5-multicdn_arm64-v8a-release.apk`
- `armeabi-v7a-unsigned/OneringVPN-MultiCDN_v2.3.5-multicdn_armeabi-v7a-release.apk`
- `x86_64-unsigned/OneringVPN-MultiCDN_v2.3.5-multicdn_x86_64-release.apk`
- `x86-unsigned/OneringVPN-MultiCDN_v2.3.5-multicdn_x86-release.apk`
- `universal-unsigned/OneringVPN-MultiCDN_v2.3.5-multicdn_universal-release.apk`

**Note:** APKs will NOT be signed (cannot be installed directly without signing)

---

## How to Sign APKs Locally

### Method 1: Using apksigner (Recommended)

```bash
# Sign APK
apksigner sign \
  --ks /path/to/daisy-app.keystore \
  --ks-key-alias daisy-app \
  --out signed-output.apk \
  unsigned-input.apk

# Enter keystore password when prompted
# Enter key password when prompted

# Verify signature
apksigner verify --verbose signed-output.apk
```

### Method 2: Using jarsigner

```bash
# Sign APK
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 \
  -keystore /path/to/daisy-app.keystore \
  unsigned-input.apk daisy-app

# Verify
jarsigner -verify -verbose -certs unsigned-input.apk
```

### Method 3: Batch Sign All APKs

```bash
#!/bin/bash
# sign-all-apks.sh

KEYSTORE="/path/to/daisy-app.keystore"
ALIAS="daisy-app"

for apk in *-release.apk; do
  if [[ ! "$apk" =~ signed ]]; then
    output="${apk/.apk/-SIGNED.apk}"
    echo "Signing: $apk → $output"
    apksigner sign --ks "$KEYSTORE" --ks-key-alias "$ALIAS" --out "$output" "$apk"
    echo "✅ Signed: $output"
  fi
done

echo "All APKs signed successfully!"
```

---

## Workflow Files Status

| File | Status | Purpose |
|------|--------|---------|
| `.github/workflows/build.yml` | ✅ Modified | Main workflow - unsigned builds |
| `.github/workflows/build.yml.backup` | ✅ Created | Backup of signed version |
| `.github/workflows/build-apk.yml` | ⚠️ Unchanged | Alternative workflow (already unsigned) |
| `WORKFLOW_UNSIGNED_BUILD.md` | ✅ Created | Complete documentation |
| `UNSIGNED_BUILD_SUMMARY.md` | ✅ This file | Summary and instructions |

---

## Git History

```
6709375 - ci: disable APK signing - build unsigned APKs for local signing
a854456 - fix: Change assemblePlaystoreRelease to assembleRelease in build-apk.yml
64fa4d4 - ci: Trigger build after submodule fix
```

---

## Verification Checklist

- [x] Workflow file modified correctly
- [x] Keystore decoding step disabled
- [x] Signing parameters removed from Gradle command
- [x] Artifact names updated with `-unsigned` suffix
- [x] Warning header added to workflow
- [x] Backup created
- [x] Documentation written
- [x] Changes committed
- [x] Changes pushed to main branch
- [ ] Build triggered (should start automatically)
- [ ] Build completes successfully (pending)
- [ ] Unsigned APKs uploaded as artifacts (pending)
- [ ] Local signing tested (user action required)

---

## What Happens Next

1. **GitHub Actions will automatically trigger** (push to main branch)
2. **Build will run** (~15-20 minutes):
   - Compile code ✅
   - Build libv2ray.aar from source ✅
   - Generate unsigned APKs ✅
   - Upload artifacts ✅
3. **User downloads artifacts** from Actions tab
4. **User signs APKs locally** with their keystore
5. **User distributes signed APKs**

---

## Troubleshooting

### If Build Fails

**Check for:**
- Submodule checkout issues
- NDK/SDK setup problems
- libv2ray build errors
- Gradle configuration issues

**Note:** Build should NOT fail due to signing (signing is disabled)

### If APKs Won't Install

**Cause:** APKs are unsigned  
**Solution:** Sign them locally before installation

### To Restore Signed Builds

```bash
cd /home/daisy/mayumi/Experimen/golang/github/OneringVPN-MultiCDN
git checkout a854456 -- .github/workflows/build.yml
# Or use backup:
cp .github/workflows/build.yml.backup .github/workflows/build.yml
git add .github/workflows/build.yml
git commit -m "ci: restore signed APK workflow"
git push origin main
```

---

## Related Files

- **Main Workflow:** `.github/workflows/build.yml`
- **Full Documentation:** `WORKFLOW_UNSIGNED_BUILD.md`
- **Bug Fixes:** Commit `0ef67d89` (libv2ray.aar update for speed display + cert fetch)
- **Multi-CDN:** Implemented in v2rayNG code
- **DPI Evasion:** Phase 2 active

---

**Status:** ✅ COMPLETE - Workflow configured for unsigned builds  
**Next Step:** Monitor GitHub Actions build (should trigger automatically)  
**Final Step:** Download artifacts and sign locally before distribution

---

**Repository:** shizukumiray-hue/OneringVPN-MultiCDN  
**Branch:** main  
**Last Commit:** 6709375  
**Push Time:** 2026-08-23 15:57 UTC  
