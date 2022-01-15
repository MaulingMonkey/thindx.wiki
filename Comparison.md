# DirectX

### thindx

* ✔️ docs, examples, crosslinks to <https://docs.microsoft.com/>
* ✔️ safe fns where possible and reasonable
* ✔️ safer abstractions than raw FFI even when `unsafe` is required
* ⚠️ major semver churn
* ❌ not yet sound

### Use [winapi](http://docs.rs/winapi/) directly.

* ✔️ leaner mappings
* ✔️ fairly stable semver
* ⚠️ everything is `unsafe`... but sound!
* ⚠️ basic docs only show type/fn signatures

### Use [windows](https://microsoft.github.io/windows-docs-rs/doc/windows/) directly.

* ⚠️ most DirectX stuff is `unsafe`
* ⚠️ major semver churn
* ⚠️ basic docs only show type/fn signatures... on custom github pages
* ❌ not yet sound


### TODO

* [ ] Table-ify comparisons?
* [ ] Compare vs non-DirectX stuff?
