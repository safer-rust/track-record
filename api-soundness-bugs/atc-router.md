# Kong atc-router

| Pull Request/Issue | API | Info | Contributor |
| --- | --- | --- | --- |
| [360](https://github.com/Kong/atc-router/issues/360) | `TryFrom<&CValue>` | The safe conversion can dereference an invalid raw pointer, causing undefined behavior. | hxuhack |
| [361](https://github.com/Kong/atc-router/issues/361) | `router_get_fields` | The safety documentation allows a single `usize` for `fields_len`, but the function writes one length per field. | hxuhack |
