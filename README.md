# La Macchini app updates

Public download location for the encrypted over-the-air bundles of the La Macchini app (CapGo).

- `stable.json` is the manifest the app reads: version, allowed native builds, bundle URL, checksum and session key.
- Bundles are release assets (`app-<version>`). They are encrypted; only the app can open them.

Nothing here is edited by hand. The **Release OTA** workflow in `lamacchini/app` builds a bundle and pushes it to a
branch `incoming/app-<version>`; the **Publish OTA** workflow here checks it, creates the release, checks the public
download and only then switches `stable.json`.
