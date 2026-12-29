# Installation and first launch

[Русский](../ru/installation.md) | [Contents](README.md)

| Version | Status |
| --- | --- |
| Demo 2, 2026-12-28 | Published Windows x64 preview |
| Full release | Not released |

1. Download [Vostok-Studio-Demo-2-Setup-x64.exe](https://github.com/chel38/vostok-studio/releases/download/demo-20261228-v2/Vostok-Studio-Demo-2-Setup-x64.exe).
2. Run the installer and select a dedicated installation folder. This installer includes the .NET Desktop Runtime and WebView2 prerequisites; separate manual installation is normally unnecessary.
3. Open Studio using the installed shortcut or `Vostok.Studio.exe`.
4. To uninstall, use Windows Installed apps or the uninstaller in Studio's directory. Keep projects separate from application files.

![Studio editor](../images/studio-en-light.png)

Development build `0.1.0-dev` screenshot. Individual controls may differ from Demo 2.

| Check | Demo 2 status |
| --- | --- |
| Install, launch, uninstall with prerequisites present | Verified |
| Install missing prerequisites on clean Windows | Separate verification pending |
| Installer code signature | Unsigned; Windows may display warnings |
| Update and lightweight online installer | Planned |

Compare the download hash with [SHA256SUMS.txt](https://github.com/chel38/vostok-studio/releases/download/demo-20261228-v2/SHA256SUMS.txt):

```powershell
Get-FileHash .\Vostok-Studio-Demo-2-Setup-x64.exe -Algorithm SHA256
```

[Release notes](https://github.com/chel38/vostok-studio/releases/tag/demo-20261228-v2) | [First project](getting-started.md)
