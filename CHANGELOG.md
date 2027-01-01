# Changelog

## 0.2.1

- Fixed: `dedup`, `dedup_by` and `dedup_by_key` now preserve a `None` from a source iterator that later resumes.
  As a result, `dedup_by_key` no longer removes duplicates across such a `None`.

## 0.2.0

- Changed: `dedup` and `dedup_by` no longer require items to implement `Clone`.
- Changed: `dedup` and `dedup_by` now read ahead to the next distinct item, or the end of the source, before returning an item.
  With a source that blocks, such as a channel, an item is returned only once the next distinct one arrives or the source ends.
- Changed: the crate now uses edition 2024, which requires Rust 1.85 or later.
