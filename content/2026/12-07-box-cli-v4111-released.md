---
applied_at: '2026-12-07'
applies_to:
  - cli
is_impactful: false
is_new_feature: false
release_source_url: 'https://github.com/box/boxcli/releases/tag/v4.11.1'
collapse: true
---

# Box CLI `v4.11.1` released

### Platform and Packaging Updates

* Pin bundled Node.js to `22.23.4` (OpenSSL 3.5+) in all tarballs and installers for post-quantum TLS (`X25519MLKEM768`) ([#757][1]) ([`79b274c`][2])
* **macOS requirement:** macOS tarballs (`darwin-x64`, `darwin-arm64`) now require **macOS 11 or later** (macOS installers already required macOS 11; npm users are unaffected and `engines.node` remains `>=18.0.0`)

[1]: https://github.com/box/boxcli/pull/757

[2]: https://github.com/box/boxcli/commit/79b274c091b61a44e72f874d52d5a4d9f5a4c75a
