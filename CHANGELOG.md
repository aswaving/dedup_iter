# Changelog

## 0.2.1

- Fixed: `dedup`, `dedup_by` and `dedup_by_key` now preserve a `None` from a source iterator that later resumes.
  As a result, `dedup_by_key` no longer removes duplicates across such a `None`.
