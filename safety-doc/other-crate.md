This file contains contributions for other crates in Crates.io

| Crate-name | Pull Request | API | Info | Contributor |
| --- | --- | --- | --- | --- |
| hashbrown | [fix safety doc for HashTable::get_disjoint_unchecked_mut](https://github.com/rust-lang/hashbrown/pull/774) | HashTable | Fix safety doc | yilin0518 |
| smallvec | [Fix safety requirement of RawSmallVec::try_grow_raw](https://github.com/smallvec/smallvec/pull/961) | RawSmallVec | Fix safety doc | yilin0518 |
| crossbeam-utils | [Missing safety requirement in Parker::from_raw and Unparker::from_raw](https://github.com/crossbeam-rs/crossbeam/issues/1395) | Parker, UnParker | Fix safety doc | yilin0518 |
| zerovec | [zerovec: Divide-by-zero panic when parsing/deserializing bytes for ZST ULE types](https://github.com/unicode-org/icu4x/issues/9089) | ZST ULE | API panic bug | yilin0518 |
| bytes | [Adjust the safety requirements of UninitSlice::from_raw_parts_mut](https://github.com/tokio-rs/bytes/pull/882) | UninitSlice | Fix safety doc | yilin0518|
| bytes | [Add safety requirements for BytesMut::set_len](https://github.com/tokio-rs/bytes/pull/885) | BytesMut | Fix safety doc | yilin0518|
| bytes| [Add safety section for BufMut trait](https://github.com/tokio-rs/bytes/pull/886) | BufMut | Fix safety doc | yilin0518|
| fixedbitset | [Fix wrong safety requirement of FixedBitset::copy_bit_unchecked](https://github.com/petgraph/fixedbitset/pull/152) | FixedBitset | Fix safety doc | yilin0518|
| arrayVec| [Add safety section and invariants for ArrayString and ArrayVec](https://github.com/bluss/arrayvec/pull/336)| ArrayString and ArrayVec | Fix safety doc | yilin0518|
| backtrace | [Add safety requirements for unsynchronized operations](https://github.com/rust-lang/backtrace-rs/pull/795)| trace_unsynchronized | Fix safety doc | yilin0518|
| httparse | [Modify safety doc of Bytes methods](https://github.com/seanmonstar/httparse/pull/237) | Bytes | Fix safety doc | yilin0518|
| memchr | [Safety docs of is_equal_raw and (r)find_raw need to be improved](https://github.com/BurntSushi/memchr/issues/249) | equal_raw, (r)find_raw | Fix safety doc | yilin0518|
| bumpalo | [Missing safety requirement in Bump::iter_allocated_chunks_raw and Bump::reset_to_raw_checkpoint](https://github.com/fitzgen/bumpalo/issues/372)| Bump | Fix safety doc | yilin0518 |
| socket2 | [socklen_t logically can be negative in windows and safety requiement missing in SockAddr](https://github.com/rust-lang/socket2/issues/722) | SockAddr | Fix safety doc | yilin0518|
| spin | [Missing safety requirement in Mutex/SpinMutex/FairMutex/TicketMutex::force_unlock](https://codeberg.org/zesterer/spin/issues/200)| force_unlock | Fix safety doc | yilin0518|
| spin| [RwLock::force_read_decrement doe not check UPGRADED bit](https://codeberg.org/zesterer/spin/issues/201)| RwLock::force_read_decrement | Bug found | yilin0518|
| spin| [Missing RwLockUpgradableGuard requirement in RwLock::force_write_unlock](https://codeberg.org/zesterer/spin/issues/202)| RwLock | Fix ssafety doc | yilin0518|
| spin| [Modify doc of Once::force_into_inner, get_mut_unchecked and into_inner_unchecked](https://codeberg.org/zesterer/spin/issues/203)| Once | Fix safety doc | yilin0518|
| regex-automata| [Fix: modify some docs of trait and method](https://github.com/rust-lang/regex/pull/1451) | Automaton  | Fix docs | yilin0518|
| portable-atomic | [Update the doc of Atomic type, consistent with standard library](https://github.com/taiki-e/portable-atomic/pull/267)| Atomic types | Fix docs and add new code | yilin0518 |
| zerovec | [zerovec: Missing type/format parameter requirement in safety docs of from_bytes_unchecked](https://github.com/unicode-org/icu4x/issues/9092)| from_bytes_unchecked | Fix safety doc | yilin0518 |
| allocator-api2 | [Missing safety precondition in Box<T>::from_raw_in and Box<T>::from_non_null_in](https://github.com/zakarumych/allocator-api2/issues/58)| Box| Fix safety doc | yilin0518 |
| allocator-api2 | [Missing safety preconditions in Vec::from_raw_parts and Vec::from_raw_parts_in](https://github.com/zakarumych/allocator-api2/issues/57)| Vec | Fix safety doc | yilin0518 |
| windows-core | [windows-core: Missing safety requirement in Interface::query](https://github.com/microsoft/windows-rs/issues/5709)| Interface | Fix safety doc | yilin0518 |
| yoke | [yoke: Incomplete # Safety preconditions on CartablePointerLike::drop_raw and CloneableCartablePointerLike::addref_raw](https://github.com/unicode-org/icu4x/issues/9094) | CartablePointerLike | Fix safety doc | yilin0518 |
| yoke | [yoke: Outdated transform_mut signature in Yokeable doc examples (missing for<'b>)](https://github.com/unicode-org/icu4x/issues/9095)| Yokeable | Fix outdated doc | yilin0518 |
| generic-array | [sequence::Unflatten does not enforce divisibility (NM % N == 0), silently truncating references and skipping ZST drops](https://github.com/fizyk20/generic-array/issues/175) | Unflatten | Bug found | yilin0518 |
| generic-array | [Doc improvement of ArrayLength and GenericArray::assume_init](https://github.com/fizyk20/generic-array/issues/176)| ArrayLength | Fix safety doc | yilin0518|
