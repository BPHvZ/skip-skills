# Skip CLI Reference

## Installation

```bash
# Install Skip via Homebrew
brew install skiptools/skip/skip

# Verify installation
skip checkup

# Update Skip
skip upgrade
```

## Project Creation

### skip create (Interactive)
Interactive wizard that creates a new Skip project:

```bash
skip create
```

Prompts for:
- Project name
- Organization identifier (e.g., com.example)
- Skip mode (Fuse or Lite)
- Template (app, framework)
- Additional options

### skip init (Non-Interactive)
Create a project without prompts:

```bash
# Create an app project
skip init --appid com.example.myapp --project-name MyApp

# Create a framework
skip init --appid com.example.myframework --project-name MyFramework --template framework

# Specify mode
skip init --appid com.example.myapp --project-name MyApp --mode native     # Fuse
skip init --appid com.example.myapp --project-name MyApp --mode transpiled  # Lite
```

**Options:**
| Flag | Description |
|------|-------------|
| `--appid` | Bundle identifier (e.g., com.example.myapp) |
| `--project-name` | Project name |
| `--template` | `app` or `framework` |
| `--mode` | `native` (Fuse) or `transpiled` (Lite) |
| `--output-folder` | Output directory |
| `--open` | Open in Xcode after creation |

## Building & Testing

### skip test
Run cross-platform tests (both iOS and Android):

```bash
# Run all tests
skip test

# Run specific test
skip test --filter MyTestCase/testSpecificFunction

# Verbose output
skip test -v
```

### skip export
Export the Android build (APK or AAB):

```bash
# Export APK
skip export --project Darwin/MyApp.xcodeproj --appid com.example.myapp

# Export AAB (for Play Store)
skip export --project Darwin/MyApp.xcodeproj --appid com.example.myapp --aab

# Specify output directory
skip export --project Darwin/MyApp.xcodeproj --appid com.example.myapp --output ./builds/
```

**Options:**
| Flag | Description |
|------|-------------|
| `--project` | Path to .xcodeproj |
| `--appid` | Bundle identifier |
| `--aab` | Build Android App Bundle instead of APK |
| `--output` | Output directory |
| `--release` | Build in release mode |
| `--signing-key` | Path to Android signing key |

## Diagnostics

### skip checkup
Verify Skip installation and environment:

```bash
skip checkup
```

Checks:
- Xcode version and command line tools
- Skip plugin installation
- Android SDK installation
- Java/JDK version
- Gradle version
- Required environment variables

### skip doctor
Diagnose and attempt to fix common issues:

```bash
skip doctor
```

Automatically resolves:
- Missing Android SDK components
- Gradle configuration issues
- Environment variable problems
- Plugin installation issues

### skip verify
Verify a project's configuration:

```bash
skip verify
```

Checks:
- Package.swift structure
- skip.yml validity
- Target/dependency configuration
- Plugin setup

## Upgrade & Maintenance

### skip upgrade
Update Skip to the latest version:

```bash
# Update Skip CLI and tools
skip upgrade

# Check for available updates
skip upgrade --check
```

## Android-Specific Commands

### skip android build
Build the Android project directly:

```bash
skip android build
```

### skip android test
Run Android tests:

```bash
skip android test

# On specific device/emulator
ANDROID_SERIAL=emulator-5554 skip android test
```

### skip android emulator
Manage Android emulators:

```bash
# Create a new AVD
skip android emulator create

# Create with specific configuration
skip android emulator create --name "Pixel_7_API_34" --device "pixel_7"

# Launch emulator
skip android emulator launch

# Launch specific emulator
skip android emulator launch --name "Pixel_7_API_34"
```

### skip android sdk
Manage Android SDK installations:

```bash
# Install SDK components
skip android sdk install

# List available SDK packages
skip android sdk list

# Install specific API level
skip android sdk install --api 34
```

### skip android devices
List connected Android devices and emulators:

```bash
skip android devices
```

## App Icon Generation

### skip icon
Generate app icons for both platforms from a source image:

```bash
# Generate icons from a source image
skip icon --source icon.png

# Specify project
skip icon --source icon.png --project Darwin/MyApp.xcodeproj
```

## Environment & Configuration

### Skip.env
Project-level environment configuration file:

```bash
# Skip.env
ANDROID_HOME=/Users/username/Library/Android/sdk
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home
SKIP_ACTION=launch
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SKIP_ACTION` | Android build action: `launch`, `build`, `none` | `launch` |
| `ANDROID_HOME` | Android SDK path | Auto-detected |
| `JAVA_HOME` | JDK path | Auto-detected |
| `ANDROID_SERIAL` | Target device/emulator for testing | First available |
| `SKIP_GRADLE_ARGS` | Additional Gradle arguments | — |

## Common Workflows

### New App Development
```bash
skip create                                    # Create project
cd MyApp
open Darwin/MyApp.xcodeproj                   # Open in Xcode
# Build & Run — both platforms build automatically
```

### New Framework Development
```bash
skip init --template framework --appid com.example.mylib --project-name MyLib
cd MyLib
swift test                                     # Build & test both platforms
```

### Release Workflow
```bash
skip checkup                                   # Verify environment
skip verify                                    # Verify project
skip test                                      # Run all tests
skip export --project Darwin/MyApp.xcodeproj \ # Export Android build
  --appid com.example.myapp --aab --release
```

### Troubleshooting Workflow
```bash
skip doctor                                    # Auto-fix common issues
skip checkup                                   # Verify environment
skip verify                                    # Verify project config
swift package clean                            # Clean build artifacts
swift package resolve                          # Re-resolve dependencies
```

### CI/CD Commands
```bash
# Install Skip in CI
brew install skiptools/skip/skip

# Headless build
skip export --project Darwin/MyApp.xcodeproj --appid com.example.myapp --aab --release

# Run tests without UI
skip test --no-color

# Verify before build
skip checkup && skip verify && skip test
```
