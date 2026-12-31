# Installation and first launch

Project author: chel38. Version 0.1.0-dev, development build. [Русский](../ru/installation.md) | [Contents](README.md)

## Where to obtain Studio

No public installer is available at the time of this review. Do not fetch old copies from third-party websites. Verified builds will appear on the [Releases page](https://github.com/chel38/vostok-studio/releases).

Windows x64 is the intended platform. Exact requirements will be provided with each release. The installer should prepare required components. The development build uses .NET 10 Desktop Runtime and WebView2; building a launcher in the development workflow requires the .NET SDK. See [C# and build](code-and-build.md).

## After installation

1. Open Studio with its shortcut.
2. Choose English or Russian in the View menu.
3. Select New project, then a blank project or template.
4. Save the project in its own folder, outside the installation folder.
5. Continue to [your first project](getting-started.md).

![Development start window](../images/studio-start-ru.png)

Keep your own project directory when uninstalling. A clean Windows installation, online installer, signature validation and removal are part of final acceptance.

## How to identify a version

Studio displays the version of the running build. Compare it with the downloaded package name and release description. Test builds are for evaluation, not everyday use; a verified SHA-256 checksum helps detect download corruption. A checksum alone is not a digital signature.

## Online installer

When an official release becomes available, download setup from Releases, select the folder and confirm installation of Microsoft components if required. The SDK is needed for launcher builds, not ordinary editing. The wizard shows the current file, percentage and downloaded size. Downloads can be cancelled or retried after an error. Running setup again in the same folder can repair Studio files. Store projects separately from Studio; uninstalling should not remove personal projects. The test installer has been checked locally, but no public release is available yet. Clean Windows installation is required before release.

## Updating Studio itself

1. Open Help → Studio updates.
2. Enable checks. If necessary, expand the verification key settings and enter the public key obtained from the Studio author. Without a trusted key, no check takes place.
3. Select Check for updates, or enable checks at startup and every six hours.
4. When a verified newer version is available, choose Download and install. Save open projects and confirm installation. Studio files are not replaced without confirmation.
5. If setup cannot finish, a verified previous copy is retained for recovery. Without internet, the current Studio remains usable.

![Studio update settings in a development build](../images/studio-update-settings-en.png)

Official updates will be available after a signed installer is released. Network checks are disabled by default.
