# Security

SciSlide 0.19.2 Beta 1 uses a self-signed test certificate for the launcher, update helper and installer. Windows does not publicly trust this certificate. Verify the ZIP against a checksum obtained independently from the maintainer. A hash alone cannot establish publisher identity.

- Signer — SciSlide Private Beta 2026
- Test certificate thumbprint — D5670BA0706B2096A8C19A6A2C698477AE1401CF
- Expiration — 24 December 2028. No trusted timestamp.
- [Verification and installation](INSTALL.md)

Keep automatic update checks off. This updater cannot access private releases. Stop if a signature or checksum differs or if Windows reports a security alert.

Keep security protections enabled. Never install a test certificate as a trusted root to run this beta.

If the repository offers private vulnerability reporting, use that channel. Otherwise, request a private contact from the maintainer before sending sensitive details. For ordinary issues, include the Windows version, browser, app version and steps to reproduce with sample data. Keep private research and credentials out of public reports.
