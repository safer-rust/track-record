# Rust Standard Library

## Safety Documentation and Contracts

| Pull Request | API | Info | Contributor |
| --- | --- | --- | --- |
| [155559](https://github.com/rust-lang/rust/pull/155559) | NonZero::unchecked_add, NonZero::unchecked_mul | Add safety section (syntax) | hxuhack |
| [155450](https://github.com/rust-lang/rust/pull/155450) | usize::unchecked_add, usize::unchecked_sub, usize::unchecked_mul | Remove unnecessary safety conditions | hxuhack |
| [154665](https://github.com/rust-lang/rust/pull/154665) | mem::uninitialized, mem::zeroed, mem::transmute_copy | Add safety section (syntax/semantic) | hxuhack |
| [154081](https://github.com/rust-lang/rust/pull/154081) | Rc::from_raw, Rc::from_raw_in, Arc::from_raw, Arc::from_raw_in | Add safety section (syntax) | hxuhack |
| [153384](https://github.com/rust-lang/rust/pull/153384) | CString::from_vec_unchecked, async_drop_in_place | Add safety section | hxuhack |
| [146925](https://github.com/rust-lang/rust/pull/146925) | VaListImpl::arg, intrinsic::va_copy, intrinsic::va_arg, intrinsic::va_end | Add safety section | ClearLove |
| [146870](https://github.com/rust-lang/rust/pull/146870) | Box::from_raw, Box::from_raw_in, Box::from_non_null, Box::from_non_null_in | Add missing safety preconditions | ClearLove |
| [138309](https://github.com/rust-lang/rust/pull/138309) | intrinsic::volatile_copy_nonoverlapping_memory, intrinsic::volatile_set_memory, intrinsic::typed_swap_nonoverlapping | Add safety section | ClearLove |
| [138303](https://github.com/rust-lang/rust/pull/138303) | Arc::increment_strong_count, Arc::decrement_strong_count, Arc::increment_strong_count_in, Arc::decrement_strong_count_in, Rc::increment_strong_count, Rc::decrement_strong_count, Rc::increment_strong_count_in, Rc::decrement_strong_count_in | Add missing safety preconditions | ClearLove |
| [137714](https://github.com/rust-lang/rust/pull/137714) | alloc::ffi::CStr::from_raw, alloc::str::from_boxed_utf8_unchecked | Add missing safety preconditions | ClearLove |
| [135805](https://github.com/rust-lang/rust/pull/135805) | Box::from_non_null, Box::from_non_null_in, Weak::from_raw | Add missing safety preconditions | ClearLove |
| [135009](https://github.com/rust-lang/rust/pull/135009) | Box::from_raw, Box::from_raw_in | Add missing safety preconditions | ClearLove |
| [134953](https://github.com/rust-lang/rust/pull/134953) | ptr::read_unaligned, ptr::write_unaligned | Add missing safety preconditions | ClearLove |
| [134496](https://github.com/rust-lang/rust/pull/134496) | Arc::from_raw, Arc::increment_strong_count, Arc::decrement_strong_count | Add missing safety preconditions | ClearLove |
| [158314](https://github.com/rust-lang/rust/pull/158314) | int::unchecked_div_exact | Fix incorrect unsafe debug assertion | yilin0518 |
| [158382](https://github.com/rust-lang/rust/pull/158382) | SliceIndex::get_unchecked(mut) | Add safety section (syntax)  | yilin0518 |
| [158433](https://github.com/rust-lang/rust/pull/158433) | VecDeque::nonoverlapping_ranges | Fix inconsistent safety requirement | yilin0518 |
| [158810](https://github.com/rust-lang/rust/pull/158810) | *const[T]::get_unchecked, NonNull<[T]>::get_unchecked_mut | Add supplementary information | yilin0518 |
| [2183](https://github.com/rust-lang/stdarch/pull/2183)  | _mm_stream_si32, _mm_stream_si64 | Add supplementary information | yilin0518 |
| [158804](https://github.com/rust-lang/rust/pull/158804) | *mut T::as_uninit_mut | Add supplementary information | yilin0518 |
| [159322](https://github.com/rust-lang/rust/pull/159322) | intrinsic::simd::simd_gather, intrinsic::simd::simd_scatter| Fix safety section | yilin0518 |
| [159402](https://github.com/rust-lang/rust/pull/159402) | intrinsic::simd::simd_shl/shr, intrinsic::simd::simd_funnel_shl/shr, intrinsic::simd::simd_masked_load, intrinsic::simd::simd_masked_store| Fix safety section | yilin0518 |
| [161271](https://github.com/rust-lang/rust/pull/161271) | CodePoint::from_u32_unchecked, Wtf8::from_bytes_unchecked, Wtf8::from_mut_bytes_unchecked | Add safety section | yilin0518 |
| [161292](https://github.com/rust-lang/rust/pull/161292) | alloc::Wtf8 | Add safety section and discharge | yilin0518 |
| [162854](https://github.com/rust-lang/rust/pull/162854) | atomic_load, atomic_store | Add safety section | yilin0518 |
| [163008](https://github.com/rust-lang/rust/pull/163008) | core::mem::transmute_neo | Add safety section (merged) | kiana1kaslana |
| [163093](https://github.com/rust-lang/rust/pull/163093) | intrinsic::volatile_copy_memory | Add safety doc (closed: volatile API deprecated) | kiana1kaslana |
| [163140](https://github.com/rust-lang/rust/pull/163140) | atomic_(cxchg, cxchgweak, xchg, xadd, xsub, and. nand, or, xor, max, min, umax, umin) | Add safety section | yilin0518 |
| [163141](https://github.com/rust-lang/rust/pull/163141) | disjoint_bitor, unchecked_funnel_shl, unchecked_funnel_shr | Add safety section | yilin0518 |
| [2243](https://github.com/rust-lang/stdarch/pull/2243) | __arm_mte_create_random_tag, __arm_mte_increment_tag, __arm_mte_exclude_tag, __arm_mte_set_tag, __arm_mte_get_tag, __arm_mte_ptrdiff | Add safety section | yilin0518 |
| [2241](https://github.com/rust-lang/stdarch/pull/2241) | __wfi, __wfe, __sev, __sevl, __yield, __nop | remove redundant unsafe | yilin0518 |
| [164213](https://github.com/rust-lang/rust/pull/164213) | LocalWaker::from_raw | Add safety section | yilin0518 |
| [2245](https://github.com/rust-lang/stdarch/pull/2245) | fxsave/fxrstor, xsave and bittest intrinsics | Add safety sections (closed: split into #2249, #2250, #2251, #2252 and #2253) | kiana1kaslana |
| [2249](https://github.com/rust-lang/stdarch/pull/2249) | _fxsave, _fxrstor, _fxsave64, _fxrstor64 | Document memory validity, alignment and saved-state requirements (open) | kiana1kaslana |
| [2250](https://github.com/rust-lang/stdarch/pull/2250) | _xsave, _xsaveopt, _xsavec, _xsaves and their 64-bit variants | Document save-area size, write validity and alignment requirements (open) | kiana1kaslana |
| [2251](https://github.com/rust-lang/stdarch/pull/2251) | _xrstor, _xrstors and their 64-bit variants | Document restore-area validity, alignment and format requirements (open) | kiana1kaslana |
| [2252](https://github.com/rust-lang/stdarch/pull/2252) | _xsetbv, _xgetbv | Document supported-register and legal-value requirements (open) | kiana1kaslana |
| [2253](https://github.com/rust-lang/stdarch/pull/2253) | _bittest, _bittestandset, _bittestandreset, _bittestandcomplement and their 64-bit variants | Document pointer validity and bit-index bounds (open) | kiana1kaslana |
| [164241](https://github.com/rust-lang/rust/pull/164241) | core::ptr | Improve safety requirement | yilin0518 |
| [163918](https://github.com/rust-lang/rust/pull/163918) | __wfi, __wfe, __sev, __sevl, __yield, __nop | remove unsafe mark | yilin0518 |
| [165019](https://github.com/rust-lang/rust/pull/165019) | from_utf8_unchecked/from_raw_parts | Add safety section | yilin0518 |
| [165681](https://github.com/rust-lang/rust/pull/165681) | Pattern, Searcher, ReverseSearch | Add safety section | yilin0518 |
| [165737](https://github.com/rust-lang/rust/pull/165737) | get_unchecked(_mut) | Fix safety section | yilin0518 |
| [2291](https://github.com/rust-lang/stdarch/pull/2291) | aarch64 neon | Add safety section | yilin0518 |
| [2290](https://github.com/rust-lang/stdarch/pull/2290)| wasm32 atomic operations | Add safety section | yilin0518 |

## Other Rust Contributions

Contributions to the official Rust repository that are outside safety documentation and contract standardization are recorded separately below.

| Pull Request | API | Info | Contributor |
| --- | --- | --- | --- |
| [160973](https://github.com/rust-lang/rust/pull/160973) | Vec<T,A>: PartialEq<Cow<'_, [U]>>, &mut [T]: PartialEq<Cow<'_, [U]>> | Add reverse PartialEq impls (closed: superseded by #156160) | kiana1kaslana |
| [161019](https://github.com/rust-lang/rust/pull/161019) | str::parse, from_ascii_bytes_radix_impl | SWAR acceleration for decimal parse | kiana1kaslana |
| [161607](https://github.com/rust-lang/rust/pull/161607) | signed integer div/rem methods (i8-i128) | Add #[track_caller] (merged) | kiana1kaslana |
| [162369](https://github.com/rust-lang/rust/pull/162369) | `recursion_limit` built-in attribute | Document the built-in attribute | kiana1kaslana |
| [162746](https://github.com/rust-lang/rust/pull/162746) | core::num::bignum | Use u64 limbs (closed: superseded by #162879) | kiana1kaslana |
| [162879](https://github.com/rust-lang/rust/pull/162879) | core::num::bignum | Use u64 limbs (merged) | kiana1kaslana |
| [164189](https://github.com/rust-lang/rust/pull/164189) | `windows_subsystem` built-in attribute | Document the built-in attribute (merged) | kiana1kaslana |
| [163952](https://github.com/rust-lang/rust/pull/163952) | alloc/linked_list.rs | Add call-site check | yilin0518 |
| [163445](https://github.com/rust-lang/rust/pull/163445) | alloc/str.rs| Add call-site check | yilin0518 |
| [163463](https://github.com/rust-lang/rust/pull/163463) | alloc/string.rs| Add call-site check | yilin0518 |
| [165017](https://github.com/rust-lang/rust/pull/165017) | rustdoc | distinguish experimental/internal features | yilin0518|
