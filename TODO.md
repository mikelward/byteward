# TODO

Work for both Byteward apps: the browser extension
([byteward-clients](https://github.com/mikelward/byteward-clients)) and the Android app
([byteward-android](https://github.com/mikelward/byteward-android)).

- [ ] **Review what bug reports contain**. After a few real ones, decide what to keep and what to
  filter out.
- [ ] **Marker character in generated passwords**. An opt-in setting, off by default: the user
  picks a character that every generated password includes, or starts with, so bug reports can
  recognize and hide more passwords. Offer `/ ! $ _ & + - # *`.
- [ ] **Link apps and websites**. Treat an Android app and its website as the same login, so
  one saved for either fills in both, e.g. using
  [Digital Asset Links](https://developers.google.com/digital-asset-links).
- [ ] **Live updates on Android**. While the app is open, get vault changes and login requests
  over a direct connection to the server, as the web and desktop apps do. Bitwarden's push
  notifications can't reach Byteward, because they go through Bitwarden's own Firebase project.
- [ ] **Move the extension to npm-update**. Consider making
  [npm-update](https://github.com/mikelward/npm-update) handle the extension, so it doesn't
  need Renovate as a second update tool. It would have to move exactly pinned versions, and
  do without a root `build` script.
- [ ] **Turn on Android updates**. In `byteward-android`, create the `update` environment with
  `UPDATE_APP_ID` and `UPDATE_APP_PRIVATE_KEY`, and install that GitHub App on the repository.
- [ ] **Finish the Play listing**. In Play Console, add the link to the
  [privacy policy](https://github.com/mikelward/byteward-android/blob/main/docs/PRIVACY.md), and
  fill in the Data safety form and the accessibility declaration.

## Decisions needing review

- **Extension updates**. Renovate opens one pull request every Monday, using versions that have
  been out for five days. It skips major versions, the Bitwarden SDK and desktop-only packages.
- **Android updates**. One pull request every Wednesday and Saturday, without major versions.
  The Bitwarden SDK only moves when upstream is merged.
- **Debug APKs**. Every code push to `main` publishes one, rather than one a day or on demand.
  Only the newest 10 are kept.
- **Release version names**. They stay the same as Bitwarden's, e.g. 2026.11.0, because the app
  sends its version to the server. Builds are told apart by version code.
- **Android release notes**. All of Bitwarden's changes become one line, "Include Bitwarden's
  latest changes".
- **Play listing**. The
  [title, descriptions](https://github.com/mikelward/byteward-android/tree/main/play/listings/en-US)
  and graphics live in `byteward-android` and overwrite anything typed into Play Console. The
  text calls Byteward "unofficial" and says it isn't affiliated with Bitwarden.
- **Play screenshots**. The vault, a login, the generator and Duplicate logins, in the light
  theme. CI draws them from made-up data; after a change to those screens they're redrawn and
  committed by hand.
- **Crash reports**. Turned off in the Android app, with their setting hidden, because Byteward has
  nowhere to receive them.
- **Privacy links**. About opens Byteward's policy. The link shown when creating an account still
  opens Bitwarden's, because the account is with them.

## Decisions

- **No Firebase for now** (maintainer, 2026-12-30). A project of our own wouldn't bring push
  notifications, only crash reports, and Play Console already shows basic ones.
