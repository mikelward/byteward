# TODO

Work for both Byteward apps: the browser extension
([byteward-clients](https://github.com/mikelward/byteward-clients)) and the Android app
([byteward-android](https://github.com/mikelward/byteward-android)).

- [ ] **Dedupe flow**. Find duplicate logins and let the user review, merge or delete them.
- [ ] **Link apps and websites**. Treat an Android app and its website as the same login, so
  one saved for either fills in both, e.g. using
  [Digital Asset Links](https://developers.google.com/digital-asset-links).
- [ ] **Move the extension to npm-update**. Consider making
  [npm-update](https://github.com/mikelward/npm-update) handle the extension, so it doesn't
  need Renovate as a second update tool. It would have to move exactly pinned versions, and
  do without a root `build` script.
- [ ] **Turn on Android updates**. In `byteward-android`, create the `update` environment with
  `UPDATE_APP_ID` and `UPDATE_APP_PRIVATE_KEY`, and install that GitHub App on the repository.
- [ ] **Set up Android releases**. Create the signing key, the Play Console app and the
  `production` environment, following
  [byteward-releases.md](https://github.com/mikelward/byteward-android/blob/main/docs/byteward-releases.md).
- [ ] **Write the Play listing**. Description, screenshots, privacy policy, Data safety form and
  accessibility declaration.
- [ ] **Delete old debug prereleases**. Each code push to `byteward-android` adds one, and
  nothing removes them.
- [ ] **Stop Maven Central rate limits failing Android tests**. Downloads sometimes get error
  429. Consider a mirror or a dependency cache.

## Decisions needing review

- **Extension updates**. Renovate opens one pull request every Monday, using versions that have
  been out for five days. It skips major versions, the Bitwarden SDK and desktop-only packages.
- **Android updates**. One pull request every Wednesday and Saturday, without major versions.
  The Bitwarden SDK only moves when upstream is merged.
- **Debug APKs**. Every code push to `main` publishes one, rather than one a day or on demand.
- **Release version names**. They stay the same as Bitwarden's, e.g. 2026.11.0, because the app
  sends its version to the server. Builds are told apart by version code.
- **Android release notes**. All of Bitwarden's changes become one line, "Include Bitwarden's
  latest changes".
