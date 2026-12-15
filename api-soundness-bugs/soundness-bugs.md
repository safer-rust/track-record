# API Soundness Bugs

Total crates.io downloads were recorded on 2026-12-15. Report status is `pending`, `confirmed`, or `rejected`.

| Project | Description | crates.io Downloads | Pull Request/Issue | API | Info | Contributor | Status |
| --- | --- | ---: | --- | --- | --- | --- | --- |
| [Kong/atc-router](https://github.com/Kong/atc-router) | Rule matching engine for Kong Gateway | [15,672](https://crates.io/crates/atc-router) | [360](https://github.com/Kong/atc-router/issues/360) | `TryFrom<&CValue>` | The safe conversion can dereference an invalid raw pointer, causing undefined behavior. | hxuhack | confirmed |
| [Kong/atc-router](https://github.com/Kong/atc-router) | Rule matching engine for Kong Gateway | [15,672](https://crates.io/crates/atc-router) | [361](https://github.com/Kong/atc-router/issues/361) | `router_get_fields` | The safety documentation allows a single `usize` for `fields_len`, but the function writes one length per field. | hxuhack | pending |
| [embassy-rs/bt-hci](https://github.com/embassy-rs/bt-hci) | Bluetooth HCI types and controller traits | [1,111,329](https://crates.io/crates/bt-hci) | [112](https://github.com/embassy-rs/bt-hci/issues/112) | `FromHciBytes::from_hci_bytes` for `&[T]` | On 32-bit targets, the byte length can overflow, causing the parser to create an invalid slice. | DiuDiu777 | pending |
| [davidli2010/stack-buf](https://github.com/davidli2010/stack-buf) | Vector-like interface for stack-allocated arrays | [1,232,938](https://crates.io/crates/stack-buf) | [2](https://github.com/davidli2010/stack-buf/issues/2) | `Drain::drop`, `StackVec::swap_remove` | Both operations may violate aliasing rules under some memory models. | DiuDiu777 | pending |
| [AltSysrq/supercow](https://github.com/AltSysrq/supercow) | A common interface for owned, borrowed, and shared values | [1,268,183](https://crates.io/crates/supercow) | [2](https://github.com/AltSysrq/supercow/issues/2) | `Supercow::owned`, `Supercow::borrowed` | Both safe constructors create an uninitialized raw pointer. | DiuDiu777 | pending |
