# Installation and first launch

Project author: chel38. Guide source version: 0.1.0-dev. Verified pre-release: [Preview 10](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.10), 00.01.974c3fabe5a3.0252. Stable release is not yet ready. [Русский](../ru/installation.md) | [Contents](README.md)

## Where to obtain Studio

Setup is available from the [official Releases page](https://github.com/chel38/vostok-studio/releases). [Preview 10](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.10) is for evaluation and testing. Its description lists the exact version, size and SHA-256. Setup is not yet Windows-signed; do not download copies from third-party sites.

Preview 10 targets Windows x64. Setup offers an installation folder, installs Studio and creates a shortcut and uninstaller. .NET 10 Desktop Runtime are prepared if needed. To build your own launcher, see [Launcher build](code-and-build.md).

[Download the Windows x64 installer (91.0 MB)](https://github.com/chel38/vostok-studio/releases/download/v0.1.0-preview.10/VostokStudio-00.01.974c3fabe5a3.0252-win-x64-setup.exe). Version 00.01.974c3fabe5a3.0252. SHA-256: `11d67bb75ede6129746274c0d80be9a66d13c3a73d9c52b0e2b5dedfd3c8cab5`. The payload is signed; Windows publisher signing is not yet available. This is a pre-release.

## After installation

1. Open Studio with its shortcut.
2. Choose English or Russian in the View menu.
3. Select New project, then a blank project or template.
4. Save the project in its own folder, outside the installation folder.
5. Continue to [your first project](getting-started.md).

![Development start window](../images/studio-start-ru.png)

Keep your own project directory when uninstalling. A clean Windows installation, online installer, signature validation and removal are part of final acceptance.

## How to identify a version

Studio and the upper-right corner of its built-in guide display the running build version. The direct link above identifies the verified reference release when this article was prepared; browse the official Releases page for newer distributions. Compare it with the downloaded package name and release description. Test builds are for evaluation, not everyday use; a verified SHA-256 checksum helps detect download corruption. A checksum alone is not a digital signature.

## Online installer

Download setup from the official Releases page, select the folder and confirm installation of Microsoft components if required. The SDK is needed for launcher builds, not ordinary editing. The wizard shows the current file, percentage and downloaded size. Downloads can be cancelled or retried after an error. Running setup again in the same folder can repair Studio files. Store projects separately from Studio; uninstalling should not remove personal projects. Installation, repair and removal have been checked locally. A clean Windows test remains required before a stable release.

## Updating Studio itself

1. Open Help → Studio updates.
2. Enable checks. If necessary, expand the verification key settings and enter the public key obtained from the Studio author. Without a trusted key, no check takes place.
3. Select Check for updates, or enable background checks after startup and every six hours.
4. When a verified newer version is available, choose Download and install. Save open projects and confirm installation. Studio files are not replaced without confirmation.
5. If setup cannot finish, a verified previous copy is retained for recovery. Without internet, the current Studio remains usable.

![Studio update settings in a development build](../images/studio-update-settings-en.png)

Official updates will be available after a signed installer is released. Network checks are disabled by default.

## Checking components while working

Open Help → Studio component check. Local checks also run automatically after startup and every 15 minutes. They do not modify project files.

| Check | Meaning |
| --- | --- |
| Studio files | Installed file checksums match, or repair using official setup is required. |
| .NET build tools | Builds require x64 SDK 10.0.405 or a later patch in the same 10.0.4xx band. |
| Installer builds | Checks for Inno Setup 6.7.3. |
| Studio updates | Network checks require opt-in and a trusted author key. |

![Example warning while working; test data](../images/studio-health-banner-en.png)

An issue appears in a banner at the top. Select Details to view the reason and available action, or Dismiss until changed to keep working. A new issue appears again. Check again repeats the check. With network checks and a trusted key enabled, Studio also checks Microsoft's official metadata for a compatible SDK patch. Editing remains available offline.

![Example component check results; test data](../images/studio-health-details-en.png)

Third-party components are not installed automatically. Source buttons open official vendor websites: [.NET](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), [Inno Setup](https://jrsoftware.org/inno-setup/downloads/old). Studio itself uses a signed release manifest; an invalid signature blocks the offer to install.

The updated visual-only Studio does not require WebView2. The previously verified Preview 10 still includes the old features; this guide describes current source, not a claim that the new build is already published.
