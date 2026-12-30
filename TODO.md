# TODO

Work for both Byteward apps: the browser extension
([byteward-clients](https://github.com/mikelward/byteward-clients)) and the Android app
([byteward-android](https://github.com/mikelward/byteward-android)).

- [ ] **Dedupe flow**. Find duplicate logins and let the user review, merge or delete them.
- [ ] **Extension bug reports**. Turn on the built-in log recorder, and replace the Bitwarden
  support link with our own way to report a bug. Android comes first, in `byteward-android`.
- [ ] **Review what bug reports contain**. After a few real ones, decide what to keep and what to
  filter out.
- [ ] **Marker character in generated passwords**. An opt-in setting, off by default: the user
  picks a character that every generated password includes, or starts with, so bug reports can
  recognize and hide more passwords. Offer `/ ! $ _ & + - # *`.
- [ ] **Easier choice between personal and shared logins**. Make it quick to say whose a login is
  when generating or saving a password, e.g. radio buttons instead of the vault dropdown.
  Ideally the choice also sets which email addresses are suggested.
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
- [ ] **Finish the Play listing**. Screenshots, privacy policy, Data safety form and
  accessibility declaration. The icon, feature graphic and descriptions are done.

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

## Decisions

- **No Firebase for now** (maintainer, 2026-12-30). A project of our own wouldn't bring push
  notifications, only crash reports, and Play Console already shows basic ones.
