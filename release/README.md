# Release signing

The Play Store **upload keystore** belongs in this folder (for example
`upload-keystore.p12`). Keystore files are gitignored (`*.keystore`,
`*.jks`, `*.p12`) and must never be committed.

- Key alias: `squishypop-upload`
- The keystore password is collected from the owner through Muse's Secure
  Vault flow — it is never written into this repo, a commit, or a log.
- CI does not use a local keystore file: the GitHub Actions release job
  decodes the keystore from the `SQUISHYPOP_KEYSTORE_BASE64` repository
  secret at build time. See the "Signed release build" section of the
  project README for the full secret list.

Losing the upload keystore or its password means a slow Play Console
key-reset process — keep a private backup of both once they exist.
