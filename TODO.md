# TODO

Work for both Byteward apps: the browser extension
([byteward-clients](https://github.com/mikelward/byteward-clients)) and the Android app
([byteward-android](https://github.com/mikelward/byteward-android)).

- [ ] **Dedupe flow**. Find duplicate logins and let the user review, merge or delete them.
- [ ] **Link apps and websites**. Treat an Android app and its website as the same login, so
  one saved for either fills in both, e.g. using
  [Digital Asset Links](https://developers.google.com/digital-asset-links).
- [ ] **Update dependencies ourselves**. Consider whether to update dependencies in both apps
  between upstream syncs, e.g. to pick up security fixes sooner, or to keep waiting for
  Bitwarden. Weigh it against the extra conflicts at each sync.
