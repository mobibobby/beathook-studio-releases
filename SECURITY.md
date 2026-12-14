# Report a security or privacy problem

[Open a private report](https://github.com/mobibobby/beathook-studio-releases/security/advisories/new) for a vulnerability or possible exposure of personal information. GitHub requires sign-in. Repository maintainers can see your GitHub identity.

Include the affected version, what happened and steps using synthetic data. For exposed information, point to the affected release or page without copying the data. Never attach credentials, private files or real recordings.

## Installer verification

The 0.7.2 installer is unsigned and unnotarized. Installers through 0.6.9 contained local build paths. Use the latest download. A matching SHA-256 checksum verifies file consistency. It cannot authenticate the publisher. If a checksum differs, stop and report it privately.

Download both release files into the same folder. In Terminal, open that folder and run

```sh
shasum -a 256 -c BeatHookStudio-0.7.2-arm64.pkg.sha256
```

Look for **OK** beside the installer name before opening it.
