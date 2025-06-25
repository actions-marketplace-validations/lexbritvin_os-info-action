# 🖥️ OS Information Action

**Get detailed system information for your GitHub Actions workflows**

*Cross-platform OS detection, architecture info, and runtime environment details*

---

## ✨ Features

- 🔍 **Cross-platform detection** - Works on Linux, macOS, and Windows
- 🏗️ **Architecture identification** - Detects system architecture automatically
- 📋 **Version information** - Retrieves detailed OS version and kernel info
- 📊 **Beautiful output** - Formatted table display with emojis
- 🎯 **JSON export** - Complete system info available as structured JSON
- ⚡ **Zero dependencies** - Uses only built-in shell commands

## 🚀 Quick Start

Add this step to your workflow to collect system information:

```yaml
- name: Get System Info
  uses: lexbritvin/os-info-action@v1
  id: system-info
```

## 📖 Usage Examples

### Basic Usage

```yaml
name: System Information Demo
on: [ push, pull_request ]

jobs:
  system-info:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ ubuntu-latest, macos-latest, windows-latest ]

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: 🖥️ Collect System Information
        uses: lexbritvin/os-info-action@v1
        id: sys-info

      - name: Use System Info
        run: |
          echo "Running on: ${{ steps.sys-info.outputs.os-name }}"
          echo "Architecture: ${{ steps.sys-info.outputs.architecture }}"
```

### Working with JSON Output

```yaml
- name: Collect System Info
  uses: lexbritvin/os-info-action@v1
  id: info

- name: Parse JSON Output
  run: |
    echo '${{ steps.info.outputs.system-info }}' | jq .
    # Extract specific values from JSON
    echo "OS: $(echo '${{ steps.info.outputs.system-info }}' | jq -r '.os')"
```

## 📤 Outputs

| Output         | Description                  | Example                     |
|----------------|------------------------------|-----------------------------|
| `os-name`      | Operating system name        | `Linux`, `macOS`, `Windows` |
| `architecture` | System architecture          | `x86_64`, `arm64`, `x64`    |
| `os-version`   | Operating system version     | `Ubuntu 22.04.3 LTS`        |
| `system-info`  | Complete information as JSON | See JSON structure below    |

### JSON Output Structure

```json
{
  "os": "Linux",
  "architecture": "x86_64",
  "version": "Ubuntu 22.04.3 LTS",
  "kernel": "5.15.0-1041-azure",
  "runner": "Linux"
}
```

## 🖥️ Platform Support

| Platform       | Status         | Notes                                       |
|----------------|----------------|---------------------------------------------|
| 🐧 **Linux**   | ✅ Full Support | Detects distribution from `/etc/os-release` |
| 🍎 **macOS**   | ✅ Full Support | Uses `sw_vers` for version information      |
| 🪟 **Windows** | ✅ Full Support | Uses `systeminfo` when available            |

## 🎨 Sample Output

When the action runs, you'll see beautiful formatted output like this:

```
🖥️  System Information Collection

┌─────────────────────────────────────────────────────────────┐
│                    🖥️  SYSTEM INFORMATION                   │
├─────────────────────────────────────────────────────────────┤
│ OS Name       │ Linux                                       │
│ Architecture  │ x86_64                                      │
│ OS Version    │ Ubuntu 22.04.3 LTS                          │
│ Runner OS     │ Linux                                       │
└─────────────────────────────────────────────────────────────┘
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**⭐ Star this repo if you find it useful!**

Made with ❤️ for the GitHub Actions community
