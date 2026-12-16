---
applied_at: '2026-12-16'
applies_to:
  - sdks
  - java
is_impactful: true
is_new_feature: true
release_source_url: 'https://github.com/box/box-java-sdk/releases/tag/v5.22.0'
collapse: true
---

# Box Java SDK `v5.22.0` released

### ⚠ BREAKING CHANGES

* **boxsdkgen:** Make shared link access immutable and required in constructors ([box/box-openapi#634][1]) ([#2132][2])

### New Features and Enhancements

* **boxsdkgen:** add AI sessions API manager and documentation (box/box-openapi[#630][3]) ([#2100][4]) ([`c032e6e`][5])

* **boxsdkgen:** Rename search deleted user IDs to `deleter_user_ids` (box/box-openapi[#631][6]) ([#2105][7]) ([`7190a4d`][8])

### Bug Fixes

* **boxsdkgen:** Stop Java proxy authentication retries after 407 responses (box/box-codegen[#1024][9]) ([`b3a015c`][10])

[1]: https://github.com/box/box-openapi/issues/634

[2]: https://github.com/box/box-java-sdk/issues/2132

[3]: https://github.com/box/box-java-sdk/issues/630

[4]: https://github.com/box/box-java-sdk/issues/2100

[5]: https://github.com/box/box-java-sdk/commit/c032e6e63eaf7733adcaef945aa7cd716ac315ff

[6]: https://github.com/box/box-java-sdk/issues/631

[7]: https://github.com/box/box-java-sdk/issues/2105

[8]: https://github.com/box/box-java-sdk/commit/7190a4d5ef2d13645bceaea5ea23e3f7becca6a9

[9]: https://github.com/box/box-java-sdk/issues/1024

[10]: https://github.com/box/box-java-sdk/commit/b3a015c0ea684e592a733e8ddbaa56b8d630f76d
