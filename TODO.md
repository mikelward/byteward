# TODO

Work for both Byteward apps: the browser extension
([byteward-clients](https://github.com/mikelward/byteward-clients)) and the Android app
([byteward-android](https://github.com/mikelward/byteward-android)).

- [ ] **Review what bug reports contain**. After a few real ones, decide what to keep and what to
  filter out.
- [ ] **Turn on dependency updates**. In both `byteward-android` and `byteward-clients`, create the
  `update` environment with `UPDATE_APP_ID` and `UPDATE_APP_PRIVATE_KEY`, and install that GitHub
  App on the repository. Turn on Issues in both, so a failed run can report itself.
- [ ] **Finish the Play listing**. In Play Console, add the link to the
  [privacy policy](https://github.com/mikelward/byteward-android/blob/main/docs/PRIVACY.md), and
  fill in the Data safety form and the accessibility declaration.

## Decisions needing review

- **Extension updates**. Renovate opens one pull request every Monday, using versions that have
  been out for five days. It skips major versions, the Bitwarden SDK and desktop-only packages.
- **Install scripts**. The extension's npm packages can't run their own code when they're
  installed. An update that adds a package with an install script fails until someone denies or
  allows it in `package.json`.
- **Android updates**. One pull request every Wednesday and Saturday, without major versions.
  The Bitwarden SDK only moves when upstream is merged.
- **Rust updates**. One pull request every Wednesday and Saturday for the desktop app's Rust
  libraries, whose checks run even though Byteward doesn't ship it. Libraries pinned to an exact
  version only move with upstream, or by hand for a security fix.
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
- **Unverified apps**. A login matched only by an app's package name is still offered, listed
  last with a yellow "Unverified app" warning. There's no extra step to confirm. Android 11 and
  older can't verify websites, so the warning shows more often there.
- **Website logins in apps**. Only logins that match by base domain are offered in the website's
  app. Ones set to match an exact host or address aren't.
- **Saving an app's website**. If the app's name matches a verified domain, that domain is added to
  the new login. Otherwise up to five verified hosts are added, each matching only that host.
- **App-only logins**. Settings > Vault > App-only logins adds websites to logins saved earlier. All
  of them start turned on, including shared logins you can edit, so check the list before you tap
  Add websites. Only apps installed on the phone are checked.
- **Live updates on Android**. Only the account in use gets them, so a login request for another
  account doesn't show. The connection closes a minute after you leave the app, and it's never used
  for a server without an https address.

## Decisions

- **No Firebase for now** (maintainer, 2026-12-30). A project of our own wouldn't bring push
  notifications, only crash reports, and Play Console already shows basic ones.
- **Renovate for the extension, not npm-update** (maintainer, 2026-12-30). npm-update refuses a batch
  when any indirect dependency crosses a major version. With about 3,400 packages, a trial hit
  that dozens of times, and retrying one package at a time would take many hours.
