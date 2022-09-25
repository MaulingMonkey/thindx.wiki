# Overall

### Why not [winapi]/[windows] directly?

*   This crate aims to have real doc comments for one-stop intellisense, safety documentation, etc.
*   This crate aims to make fns safe/sound/slightly rusty when possible.
    [windows] has started to broadly attempt this for UWP APIs as well,
    but this has resulted in wide sweeping soundness bugs,
    and Win32/DirectX remain exiled to unsafe-land.    
*   This crate attempts to verify individual API soundness through mass unit tests,
    fuzzing, etc. focused on DirectX's behavior specifically - to the point of
    aiming to work around what are arguably DirectX bugs.

### Why not `<crate that abstracts away DirectX>`?

*   Most other crates attempt to **hide** the underlying API as much as possible,
    improving application portability by sacrificing interoperability with
    existing DirectX code.
*   This crate instead **surfaces** the underlying API as much as possible,
    improving interoperability with existing DirectX-based code.
    Commonly, gamedev C++ middleware will accept e.g. Direct3D device/surface pointers to render to etc.
*   This crate could potentially become a middle layer that abstraction crates use for sounder internals?



# Comparison Table

| category  | thindx                                         | [winapi]                                  | [windows]              | [windows-sys] |
| --------- | ---------------------------------------------- | ----------------------------------------- | ---------------------- | ------------- |
| docs      | ✔️ [artisinal](https://docs.rs/thindx/) \[1\] | ⚠️ [api shape](http://docs.rs/winapi/)    | ⚠️ [api shape, no ~~docs.rs~~](https://microsoft.github.io/windows-docs-rs/doc/windows/)  | ⚠️ [api shape](http://docs.rs/windows-sys/) |
| semver    | ⚠️ major churn                                | ✔️ stable 0.3.x                           | ⚠️ major churn        | ⚠️ major churn        |
| safety    | ✔️ lots \[2\]                                 | ❌ none                                   | ⚠️ not for DirectX    | ❌ none               |
| soundness | ❌ unsound                                    | ⚠️ 100% `unsafe`                          | ❌ unsound            | ⚠️ 100% `unsafe`      |
| bloat     | ⚠️ safety checks                              | ✔️ lean                                   | ⚠️ conversion traits  | ⚠️ too lean: COM ptrs are void*

*   \[1\]:  docs, examples, crosslinks to <https://docs.microsoft.com/>
*   \[2\]:  safe fns everywhere possible and reasonable + safer abstractions than raw FFI even when `unsafe` is required



# Other Alternatives

*   DirectX:    [winapi], [windows]
*   SDL:        [beryllium](https://github.com/Lokathor/beryllium), [fermium](https://github.com/Lokathor/fermium), ...
*   Graphics:   [wgpu], [macroquad], [miniquad], [gfx-rs], ...



<!-- links -->

[gfx-rs]:       https://github.com/gfx-rs/gfx
[macroquad]:    https://github.com/not-fl3/macroquad
[miniquad]:     https://github.com/not-fl3/miniquad
[winapi]:       http://docs.rs/winapi/
[windows]:      https://microsoft.github.io/windows-docs-rs/doc/windows/
[windows-sys]:  http://docs.rs/windows-sys/
[wgpu]:         https://github.com/gfx-rs/wgpu/tree/v0.12
