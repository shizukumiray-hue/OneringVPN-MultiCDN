# OneringVPN-MultiCDN

**OneringVPN with Multi-CDN Support, SNI-based Configuration, and DPI Evasion**

An enhanced v2rayNG fork that simplifies Multi-CDN (bug domain) configuration with a new SNI-based format, eliminating the need for JSON editing.

[![Build Status](https://github.com/shizukumiray-hue/OneringVPN-MultiCDN/actions/workflows/build.yml/badge.svg)](https://github.com/shizukumiray-hue/OneringVPN-MultiCDN/actions)
[![License](https://img.shields.io/github/license/shizukumiray-hue/OneringVPN-MultiCDN)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/shizukumiray-hue/OneringVPN-MultiCDN)](https://github.com/shizukumiray-hue/OneringVPN-MultiCDN/releases)

---

## 🌟 Key Features

### 1. **Multi-CDN Support (Phase 0-2)**
- **JSON Format**: Full-featured Multi-CDN configuration via JSON
- **SNI Format**: New simplified comma-separated format directly in SNI field
- Automatic label generation and priority assignment
- Backward compatible with legacy `onering:host:bug` format

### 2. **SNI-Based Multi-CDN Configuration** 🚀
Type Multi-CDN domains directly in the SNI field without editing JSON:

```
onering=zoom.us,cdn2.com,server.com
```

Or with explicit labels:

```
onering=zoom.us,ruangguru=ruangguru.com,server.com
```

**How it works:**
- First entry after `onering=` becomes the default bug domain
- Named entries (e.g., `ruangguru=domain.com`) create labeled options
- Unlabeled entries get auto-generated labels (`cdn2`, `cdn3`, etc.)
- Auto-assigns priorities: 100, 90, 80, 70...

### 3. **DPI Evasion Phase 2**
- Fragment TLS ClientHello to bypass Deep Packet Inspection
- Configurable fragment sizes
- Works seamlessly with Multi-CDN

### 4. **Bug Fixes**
- ✅ Fixed speed display (Mbps/Kbps calculation)
- ✅ Fixed certificate SHA256 fingerprint fetching
- ✅ UI button alignment issues resolved
- ✅ All tests passing

---

## 📦 Installation

### Download Pre-built APKs

Download the latest version from [Releases](https://github.com/shizukumiray-hue/OneringVPN-MultiCDN/releases):

- **arm64-v8a** (64-bit ARM) - Recommended for modern devices
- **armeabi-v7a** (32-bit ARM) - For older devices
- **x86_64** (64-bit Intel/AMD) - For emulators/tablets
- **x86** (32-bit Intel/AMD) - Legacy support
- **universal** - Works on all architectures (larger file)

### Build from Source

```bash
git clone --recurse-submodules https://github.com/shizukumiray-hue/OneringVPN-MultiCDN.git
cd OneringVPN-MultiCDN
./gradlew assembleRelease
```

APKs will be in `V2rayNG/app/build/outputs/apk/`

---

## 🚀 Quick Start

### Using SNI Multi-CDN Format

1. **Open Server Configuration** in v2rayNG
2. **Go to TLS Settings** → Find the **SNI** field
3. **Enter Multi-CDN domains:**

   ```
   onering=zoom.us,ruangguru=ruangguru.com,server.example.com
   ```

4. **Save** and **Connect**

That's it! No JSON editing required.

### Configuration Examples

#### Example 1: Simple Multi-CDN
```
onering=zoom.us,cdn2.cloudflare.com,cdn3.akamai.net
```
- `zoom.us` → Default bug domain
- `cdn2.cloudflare.com` → Auto-labeled as "cdn2"
- `cdn3.akamai.net` → Auto-labeled as "cdn3"

#### Example 2: Named CDNs
```
onering=zoom.us,ruangguru=ruangguru.com,tokopedia=tokopedia.com,server.com
```
- `zoom.us` → Default (priority 100)
- `ruangguru.com` → Labeled "Ruangguru" (priority 90)
- `tokopedia.com` → Labeled "Tokopedia" (priority 80)
- `server.com` → Auto-labeled "cdn4" (priority 70)

#### Example 3: Legacy Format (Still Supported)
```
onering:zoom.us:bug.example.com
```

---

## 📖 User Guide

### What is Multi-CDN?

Multi-CDN (also called "bug domains") allows your VPN to appear as trusted traffic (like Zoom, Ruangguru, etc.) to bypass ISP throttling and censorship.

### How SNI Format Works

**Syntax:**
```
onering=<default_domain>[,<label>=<domain>|<domain>...]
```

**Rules:**
1. Must start with `onering=`
2. First domain after `=` is always the default bug domain
3. Use `label=domain` for named entries
4. Unlabeled entries get auto-generated labels
5. Priorities auto-assigned (100, 90, 80...)

**Auto-Generated Labels:**
- First entry: `onering` (default)
- Subsequent unlabeled: `cdn2`, `cdn3`, `cdn4`, etc.

### Recommended Bug Domains

Popular working domains (as of 2024):
- `zoom.us` - Zoom video conferencing
- `meet.google.com` - Google Meet
- `teams.microsoft.com` - Microsoft Teams
- `ruangguru.com` - Education platform (Indonesia)
- `tokopedia.com` - E-commerce (Indonesia)
- `cloudflare.com` - CDN provider
- `akamai.net` - CDN provider

⚠️ **Note:** Effectiveness varies by region and ISP.

---

## 🔧 Advanced Configuration

### JSON Format (Legacy)

For advanced users, JSON format is still fully supported:

```json
{
  "multicdn": {
    "enabled": true,
    "domains": [
      {
        "label": "Zoom",
        "host": "zoom.us",
        "priority": 100
      },
      {
        "label": "Ruangguru",
        "host": "ruangguru.com",
        "priority": 90
      }
    ]
  }
}
```

### DPI Evasion Settings

Enable in Settings → Advanced:
- **Fragment Size**: 100-500 bytes (default: 100)
- **Fragment Delay**: 0-100ms (default: 0)

---

## 🏗️ Architecture

### Components

1. **v2rayNG Base** - Android VPN client UI
2. **AndroidLibXrayLite** - Xray-core wrapper for Android
3. **xray-core-onering** - Custom Xray-core with Multi-CDN + SNI parser
4. **hev-socks5-tunnel** - SOCKS5 tunnel implementation

### Submodules

```
OneringVPN-MultiCDN/
├── V2rayNG/                    # Android app source
├── AndroidLibXrayLite/         # Xray-core Android library
│   └── (uses xray-core-onering)
├── hev-socks5-tunnel/          # SOCKS5 tunnel
└── docs/                       # Documentation
```

### SNI Parser Location

**File:** `xray-core-onering/common/onering/onering.go`

**Function:** `ParseMultiCDNFromSNI(sni string) (*MultiCDNConfig, error)`

**Tests:** `xray-core-onering/common/onering/onering_test.go` (13 test cases)

---

## 🧪 Testing

### Run Tests

```bash
# Xray-core tests (SNI parser)
cd xray-core-onering/common/onering
go test -v

# Android tests
cd V2rayNG
./gradlew test
```

### Test Coverage

- ✅ 13 SNI parser tests (all passing)
- ✅ Multi-CDN format validation
- ✅ Label generation
- ✅ Priority assignment
- ✅ Backward compatibility

---

## 📊 Differences from Standard v2rayNG

| Feature | v2rayNG | OneringVPN-MultiCDN |
|---------|---------|---------------------|
| Multi-CDN Support | ❌ No | ✅ Yes (JSON + SNI) |
| SNI-based Config | ❌ No | ✅ Yes |
| DPI Evasion | ❌ No | ✅ Yes (Phase 2) |
| Speed Display Fix | ❌ Buggy | ✅ Fixed |
| Cert Fetch Fix | ❌ Buggy | ✅ Fixed |
| Xray-core Version | Upstream | Custom (onering) |

---

## 🛠️ Build Instructions

### Prerequisites

- Android Studio Arctic Fox or later
- JDK 17 or later
- Android SDK (API 21+)
- NDK r21e or later
- Go 1.21+ (for building Xray-core)

### Build Steps

1. **Clone Repository:**
   ```bash
   git clone --recurse-submodules https://github.com/shizukumiray-hue/OneringVPN-MultiCDN.git
   cd OneringVPN-MultiCDN
   ```

2. **Build Xray-core AAR:**
   ```bash
   cd AndroidLibXrayLite
   ./build_aar.sh
   ```

3. **Build APK:**
   ```bash
   cd ../V2rayNG
   ./gradlew assembleRelease
   ```

4. **Sign APK (Optional):**
   ```bash
   jarsigner -keystore your-keystore.jks \
     -storepass your-password \
     app/build/outputs/apk/release/app-release-unsigned.apk \
     your-key-alias
   ```

### GitHub Actions

Automated builds run on:
- Push to `main` branch
- Pull requests
- Manual workflow dispatch

Artifacts: 5 APK variants (arm64-v8a, armeabi-v7a, x86_64, x86, universal)

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Add tests for new features
- Update documentation
- Keep commits atomic and well-described

---

## 📜 License

This project is licensed under the **GPL-3.0 License** - see [LICENSE](LICENSE) file.

### Third-Party Licenses

- [v2rayNG](https://github.com/2dust/v2rayNG) - GPL-3.0
- [Xray-core](https://github.com/XTLS/Xray-core) - MPL-2.0
- [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) - MIT

---

## 🙏 Credits

- **Original v2rayNG:** [2dust/v2rayNG](https://github.com/2dust/v2rayNG)
- **Xray-core:** [XTLS/Xray-core](https://github.com/XTLS/Xray-core)
- **Multi-CDN Concept:** Onering project
- **SNI Parser Implementation:** OneringVPN Team

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/shizukumiray-hue/OneringVPN-MultiCDN/issues)
- **Discussions:** [GitHub Discussions](https://github.com/shizukumiray-hue/OneringVPN-MultiCDN/discussions)
- **Telegram:** Coming soon

---

## ⚠️ Disclaimer

This software is provided for educational and research purposes. Users are responsible for complying with local laws and regulations. The developers assume no liability for misuse.

---

## 🗺️ Roadmap

- [x] Multi-CDN Phase 0-2 (JSON format)
- [x] SNI-based Multi-CDN parser
- [x] DPI Evasion Phase 2
- [x] Bug fixes (speed, certificate)
- [ ] Multi-CDN Phase 3 (Dynamic CDN selection)
- [ ] UI for Multi-CDN management
- [ ] CDN performance testing
- [ ] Auto-update bug domain list
- [ ] WebView-based browser dialer improvements

---

## 📈 Version History

### v2.3.5 (2026-08-23)
- ✨ **New:** SNI-based Multi-CDN parser
- ✨ **New:** Simplified comma-separated format
- 🐛 **Fixed:** Speed display calculation
- 🐛 **Fixed:** Certificate SHA256 fetching
- 🐛 **Fixed:** UI button alignment
- ⚡ **Improved:** Backward compatibility with old formats
- 🧪 **Tests:** 13 new tests for SNI parser

### v2.3.4 (Previous)
- Multi-CDN JSON format support
- DPI Evasion Phase 1-2
- Bug domain configuration

---

## 🌐 Related Projects

- [v2rayNG](https://github.com/2dust/v2rayNG) - Original Android client
- [xray-core-onering](https://github.com/shizukumiray-hue/xray-core-onering) - Custom Xray-core with Multi-CDN
- [AndroidLibXrayLite](https://github.com/shizukumiray-hue/AndroidLibXrayLite-Onering) - Xray-core Android wrapper

---

**Made with ❤️ by OneringVPN Team**
