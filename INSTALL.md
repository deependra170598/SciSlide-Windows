# Install SciSlide on Windows

## [Download SciSlide 0.19.1 Beta for Windows (64-bit)](https://github.com/deependra170598/SciSlide-Windows/releases/download/v0.19.1-beta.1/SciSlide-0.19.1-beta-Windows-x64.zip)

Click the link above to download the installer ZIP directly. You do not need a GitHub account, Git or administrator access.

**Requirements** — Windows 10 or 11 (64-bit), .NET Framework 4.8 and Microsoft Edge or Google Chrome. If you are upgrading, save your work and close SciSlide first.

**This beta is unsigned.** Windows may show an unknown-publisher warning or block installation. Keep security protections enabled. If your device blocks the app, stop and contact your administrator or the publisher.

## Install with the mouse

1. Click **[Download SciSlide](https://github.com/deependra170598/SciSlide-Windows/releases/download/v0.19.1-beta.1/SciSlide-0.19.1-beta-Windows-x64.zip)**. If asked where to save it, choose **Downloads**.
2. Press **Ctrl + J** in your browser. Beside **SciSlide-0.19.1-beta-Windows-x64.zip**, click **Show in folder**.
3. Right-click the ZIP, choose **Extract All**, then **Extract**.
4. In the extracted folder, double-click **SciSlide-Setup.exe**. Windows may hide the `.exe` ending.
5. Leave the desktop shortcut and file association selected if you want them. Leave optional update checks off. Click **Install or update**.
6. Open **Start**, type **SciSlide Beta**, then press **Enter**.

**Prefer to run without installing?** After step 3, double-click **SciSlide.exe** instead. Keep the extracted folder.

## Optional PowerShell installation

Skip this section if you already installed SciSlide. This command downloads the same ZIP, checks its SHA-256 checksum, extracts it and opens Setup. You still choose whether to install.

1. Open **Start**, type **Windows PowerShell** and open it normally.
2. Copy the entire block below using the copy button. Paste it into PowerShell and press **Enter**.
3. When Setup opens, select **Install or update**. Keep the folder printed in PowerShell if you want to remove the app later.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $url = 'https://github.com/deependra170598/SciSlide-Windows/releases/download/v0.19.1-beta.1/SciSlide-0.19.1-beta-Windows-x64.zip'
    $expected = '1446BAE03694F1F57E79BF2DC30B5B08826523BC22A7A68F0239D574B0B1E7B4'
    $folder = Join-Path $env:LOCALAPPDATA ('SciSlide\Installers\' + [guid]::NewGuid().ToString('N'))
    New-Item -ItemType Directory -Path $folder -Force | Out-Null
    $zip = Join-Path $folder 'SciSlide.zip'
    Write-Host 'Downloading SciSlide 0.19.1 from GitHub...'
    Invoke-WebRequest -Uri $url -OutFile $zip -UseBasicParsing
    if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne $expected) {
        throw 'The download did not match the published checksum. Setup was stopped.'
    }
    Expand-Archive -LiteralPath $zip -DestinationPath $folder
    $setup = Join-Path $folder 'SciSlide-Setup.exe'
    Set-Content -LiteralPath $setup -Stream Zone.Identifier -Value "[ZoneTransfer]`r`nZoneId=3" -Encoding Ascii
    Write-Host "Opening Setup. Keep this folder for removal: $folder"
    Start-Process -FilePath $setup -WorkingDirectory $folder
}
```

## Help

- **Download shows 404** — The installer is unavailable at this address. [Report a download issue](https://github.com/deependra170598/SciSlide-Windows/issues). The green **Code > Download ZIP** button only downloads the repository files.
- **Checksum mismatch** — Stop and report the issue. Do not run that installer.
- **Update or remove** — Save your work and close the app. Run a newer Setup to update, or reopen the saved **SciSlide-Setup.exe** and select **Remove**. Saved projects, local caches and browser recovery copies can remain on the computer.

[Create your first presentation](docs/Quick-Start.md) | [Privacy](PRIVACY.md)
