## xinput

#### API
* [ ] expose secret by-ordinal functions
* [x] switch to `u32` user indicies
* [ ] make audio dynamic/weak linking opt-in (by env var? should be controlled by app?)
* [x] expose deadzone constants
* [x] ~~provide deadzone utility functions~~ exposed constants instead
* [x] ~~provide API for background thread driven xinput queries~~ I decided this was out of scope. <br>
      "For performance reasons, don't call XInputGetState for an 'empty' user slot every frame. We recommend that you space out checks for new controllers every few seconds instead." \[[docs.microsoft.com](https://docs.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput)\]

#### Examples
* [ ] support keystroke events
* [ ] support guide button
* [ ] show controller connectivity (which controller(s) are connected)
* [ ] show controller battery state
* [ ] headset audio

#### Meta
* [ ] more human-friendly docs (replace C++ identifiers with short descriptions in heading 1-liners)
* [ ] stabilize as a separate re-exported crate
* [ ] more/better pre-COM tests

#### Testing
* [ ] test on older windows
* [ ] test on older xinput
* [ ] test chatpads
* [ ] test headsets



## SDK Scanning

#### API Coverage
* [x] Scan `#define`s
* [x] Map `enum { constant }`s
* [x] ~~Wildcards support~~ Footgun

#### Linting Coverage
* [ ] Teach clippy about my custom safety docs?
* [ ] Teach clippy about missing examples?
* [ ] Teach clippy about argument sections in doc blocks?
* [ ] Teach clippy about `### Returns`?
* [ ] Create wasm32-wasi stdio sandboxing linters?
* [ ] Generate coverage report based on `// SAFETY:(?! ✔️)` regexp?

## Misc
* [ ] bytemuck::TransparentWrapper ?
* [x] ~~grcov -> coveralls.io ?~~ **-> gh-pages**
