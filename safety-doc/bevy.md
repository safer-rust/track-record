| Pull Request | API | Info | Contributor |
| ------------ | --- | ---- | ----------- |
| [Add missing safety requirement](https://github.com/bevyengine/bevy/pull/25269) | write_to | fix safety doc | yilin0518 |
| [Fix from raw parts](https://github.com/bevyengine/bevy/pull/25277) | from_raw_parts | fix safety doc | yilin0518 |
| [Mark RawHandleWrapper::set_display_handle as unsafe](https://github.com/bevyengine/bevy/pull/25267) | set_display_handle | fix API signature | yilin0518 |
| [Bevy_reflect: Use into_remote to replace transmute in ReflectRemote impl](https://github.com/bevyengine/bevy/pull/25351) | ReflectRemote | fix API implementation | yilin0518 |
| [Add explicit transfer safety requirement](https://github.com/bevyengine/bevy/pull/25271) | MovingPtr::new, MovingPtr::promote, OwningPtr::new | fix safety doc | yilin0518 |
| [Add missing safety requirement](https://github.com/bevyengine/bevy/pull/25272) | ThinSlicePtr::get_unchecked, ThinSlicePtr::cast, UnsafeCellDeref::deref_mut, UnsafeCellDeref::deref | fix safety doc | yilin0518 |
| [Fix: replace fixed comps with comps calculation](https://github.com/bevyengine/bevy/pull/25293) | CompressedImageSaverUniversal::save | fix API implementation | yilin0518 |
| [Fix: remove unnecessary unsafe of ErasedBundleTemplate::apply](https://github.com/bevyengine/bevy/pull/25279) | ErasedBundleTemplate::apply | fix API signature | yilin0518 |
| [Fix use-after-free in single-threaded TaskPool::scope during unwinding](https://github.com/bevyengine/bevy/pull/25248) | TaskPool::scope | fix UB during unwinding | kiana1kaslana |
| [Fix unsound insert_by_ids with short iterator](https://github.com/bevyengine/bevy/pull/25266) | insert_by_ids | fix UB from short iterator | kiana1kaslana |
| [Document how to enable `RenderDebugOverlay`](https://github.com/bevyengine/bevy/pull/25554) | RenderDebugOverlay | add documentation (merged) | kiana1kaslana |
| [Add safety requirements for OwningPtr and MovingPtr](https://github.com/bevyengine/bevy/pull/26930) | OwningPtr, MovingPtr| Modify safety requirement | yilin0518 |
| [Modify safety requirements of MovingPtr::move_field and move_maybe_uninit_field](https://github.com/bevyengine/bevy/pull/26931) | MovingPtr | Modify safety requirement | yilin0518 |
| [Add safety requirement for impl_ptr::byte_offset and impl_ptr::byte_add](https://github.com/bevyengine/bevy/pull/26932) | impl_ptr macro | Modify safety requirement | yilin0518 |
| [Modify safety requirements of Ptr::assert_unique](https://github.com/bevyengine/bevy/pull/26933) | Ptr::assert_unique | Modify safety requirement | yilin0518 |
| [Add safety requirement for ThinSlicePtr::get_unchecked](https://github.com/bevyengine/bevy/pull/26934) | ThinSlicePtr | Modify safety requirement | yilin0518 |
