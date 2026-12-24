# Install SciSlide 0.19.2 Beta 1 on Windows

**Private testing only.** You need Windows 10 or 11 x64, .NET Framework 4.8 and Edge or Chrome. Back up your projects and close SciSlide before upgrading.

## Obtain the Windows ZIP

Use `SciSlide-0.19.2-beta-Windows-x64.zip` from the maintainer. If the [private pre-release](https://github.com/deependra170598/SciSlide-Windows/releases/tag/v0.19.2-beta.1) is available, sign in with an authorized account and select the [Windows ZIP](https://github.com/deependra170598/SciSlide-Windows/releases/download/v0.19.2-beta.1/SciSlide-0.19.2-beta-Windows-x64.zip) under Assets. The repository's Code menu downloads documentation. A 404 can mean the release is unpublished or your account lacks access.

## Verify the file before opening it

Compare the SHA-256 value with the one supplied independently by the maintainer. In Windows PowerShell, run the following check and enter the full path to the Windows ZIP. This check does not launch the installer.

```powershell
$Zip = (Read-Host 'Full path to the Windows ZIP').Trim('"')
$Expected = '8E11A23F9BFB70B00CE69992982E6D986B95FD3D9C13F71384F6BA0E05254C77'
if ((Get-FileHash -LiteralPath $Zip -Algorithm SHA256 -ErrorAction Stop).Hash -ne $Expected) {
    throw 'Checksum mismatch. Stop and contact the maintainer.'
}
'Windows ZIP checksum matches.'
```

Scan the ZIP with Microsoft Defender. Right-click it and choose **Extract All**. Check the digital signatures in the properties of `SciSlide.exe` and `SciSlide-Setup.exe` against the [private test certificate details](SECURITY.md). Windows may report an untrusted publisher because this build is self-signed. Follow your device policy. If blocked, if a detection appears, or if the certificate differs, stop and contact the maintainer. Keep protection enabled. Never install the test certificate as a trusted root.

## Install or upgrade

1. Open **SciSlide-Setup.exe** from the extracted folder.
2. Choose your shortcut and file association preferences. Leave **Check GitHub daily at launch and download updates** unchecked, including when upgrading an existing installation.
3. Select **Install or update**, then launch **SciSlide Beta** from Start.
4. Check that the editor shows **0.19.2**. Reopen a copy of a project and verify it before saving changes.

For portable use, open **SciSlide.exe** from the verified folder instead. Keep the extracted files. Both installation types require manual upgrades for this beta.

To uninstall, close SciSlide, reopen the matching Setup and choose **Remove**. Saved projects, local caches, downloads and browser recovery data can remain.

[Create your first presentation](docs/Quick-Start.md) · [Privacy](PRIVACY.md)
