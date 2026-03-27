# OCOM Printer SDKs

Maven repository hosting Android SDK (AAR) files for OCOM thermal printers.

## Overview

This repository provides the `autoreplyprint` SDK for integration with OCOM thermal printers. The SDK is published to GitHub Packages and can be consumed by Android projects.

## Package Information

- **Group ID**: `org.pedaids`
- **Artifact ID**: `autoreplyprint`
- **Latest Version**: `1.1.1`
- **Type**: Android Archive (AAR)

## Usage

### Adding the Repository

Add the GitHub Packages Maven repository to your project's `build.gradle`:

```gradle
repositories {
    google()
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/EGPAFMalawiHIS/ocom-sdks")
    }
}
```

### Adding the Dependency

Add the SDK dependency to your module's `build.gradle`:

```gradle
dependencies {
    implementation "org.pedaids:autoreplyprint:1.1.1"
}
```

## Available Versions

- `1.1.1` - Latest
- `1.1.0`
- `1.0.1`

## Publishing (For Maintainers)

### Prerequisites

- GitHub Personal Access Token with `write:packages` scope
- Write access to the repository

### Setup Credentials

Add your GitHub credentials to `~/.gradle/gradle.properties`:

```properties
gpr.user=your-github-username
gpr.key=your-personal-access-token
```

**Note**: Make sure this file has restricted permissions:
```bash
chmod 600 ~/.gradle/gradle.properties
```

### Steps to Publish

1. Update the version in `build.gradle`:
   ```gradle
   version = "1.1.1"
   ```

2. Publish the package:
   ```bash
   ./gradlew publish
   ```

### Creating a Personal Access Token

1. Go to GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. Click **Generate new token (classic)**
3. Give it a descriptive name (e.g., "OCOM SDK Publishing")
4. Select scopes:
   - `write:packages`
   - `read:packages`
5. Click **Generate token**
6. Copy the token and add it to your `~/.gradle/gradle.properties`

## Related Projects

- [cap-label-printer-plugin](https://github.com/egpaf-global/cap-label-printer-plugin) - Capacitor plugin that uses this SDK

## Support

For issues or questions, please open an issue in this repository.
