# Installing SciSlide on Windows

Use 64-bit Windows 10 or 11 with .NET Framework 4.8 and Microsoft Edge or Google Chrome. Save any recovery drafts from older versions to JSON first.

1. Download the Windows x64 ZIP and matching checksum from the same release.
2. In PowerShell in the download folder, run `Get-FileHash .\SciSlide-0.19.1-beta-Windows-x64.zip -Algorithm SHA256`. Compare the result with the .sha256.txt file. Stop if they differ.
3. Choose **Extract All**. For portable use, open **SciSlide.exe**. To install for your account, run **SciSlide-Setup.exe** and select **Install or update**.
4. Choose the optional desktop shortcut and .scislide file association if wanted. Keep Setup for removal. Leave updates off unless you have confirmed the official repository.

This release is unsigned. Windows may display a warning or block launch. Follow your device policy and keep security features enabled.

## Update or remove

Save your work and close SciSlide. Run the newer Setup to update, or run Setup again and choose Remove. Saved presentations, recovery history and local caches can remain on the computer. See [Privacy](PRIVACY.md).

[Start a presentation](docs/Quick-Start.md)
