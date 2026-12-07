---
applied_at: '2026-12-07'
applies_to:
  - sdks
  - dotnet
is_impactful: true
is_new_feature: true
release_source_url: 'https://github.com/box/box-windows-sdk-v2/releases/tag/v6.24.0'
collapse: true
---

# Box Windows SDK `v6.24.0` released

### ⚠ BREAKING CHANGES

* **boxsdkgen:** Include `access` in shared link fields and constructors ([box/box-openapi#634][1]) ([#1786][2]) ([`1df8e57`][3])

### **Bug Fixes:**

* Stop forcing TLS 1.2 so TLS 1.3 can be negotiated ([#1787][4]) ([`67bc5b8`][5])

[1]: https://github.com/box/box-openapi/pull/634

[2]: https://github.com/box/box-windows-sdk-v2/pull/1786

[3]: https://github.com/box/box-windows-sdk-v2/commit/1df8e57543c8d4081df012174a9953f821d04615

[4]: https://github.com/box/box-windows-sdk-v2/issues/1787

[5]: https://github.com/box/box-windows-sdk-v2/commit/67bc5b8481f6f7c86f88e7248ab156ee195d8788
