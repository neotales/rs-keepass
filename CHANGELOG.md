# Changelog

All notable changes to `neotales-keepass` and `neotales-keepass-platform` are
documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.0-alpha.2] - 2026-11-25

### Added

- `KdbxWriteOptions::recommended()` for modern KDBX 4.1 defaults (Argon2id, GZip, AES-256).
- `KeePassDatabase::write_options` to capture and preserve loaded KDBX 4 writer settings across round trips.
- Steam Guard, HOTP, and relaxed `otpauth://` / KeePass 2.x OTP parameter parsing and fallback support (`OtpEncoder`, `OtpUriParams`, `Hotp`, `KeePassXcOtp`).
- `KdbxLimitDetail` and `KdbxLimitParameter::Argon2Work` for reporting combined Argon2 work budget rejections.
- `history_limits_valid` helper for validating `KeePassMeta` history limits.

### Changed

- Updated `Entry::new` default `icon_id` from `48` to `0`.
- Changed `KeePassMeta::history_max_items` and `KeePassMeta::history_max_size` from `Option<u64>` to `Option<i64>` so the KeePass `-1` unlimited sentinel is represented losslessly.
- Updated `zeroize` pin to `=1.9.1` (which redacts `Zeroizing<T>` in `Debug`), while keeping defensive hand-written `Debug` implementations on key-bearing types.
- Clarified `keepass/src/lib.rs`, `keepass/src/model.rs`, and `keepass/README.md` documentation around KDBX 3 vs. KDBX 4 authentication, `Zeroizing` `Debug` behavior, and writer defaults.

### Fixed

- Fixed KDBX 4 `InnerHeader` binary record serialization/parsing so binary attachment records do not advance or desynchronize the inner stream cipher.
- Fixed KeePass XML parsing to preserve document order across mixed child elements and groups/entries.
- Fixed KDBX 3 binary attachment ID ordering on save/load.
- Enforced XML 1.0 character validation in KeePass XML reading and writing.
- Enforced combined Argon2 work budget checks (`memory_kib * time`) alongside individual parameter limits.
- Fixed `WindowsDpapiProvider` in `neotales-keepass-platform` to move decrypted plaintext bytes into `SecretBytes` without leaving an extra copy on the heap.

## [0.0.0-alpha.1] - 2026-11-20

### Added

- Initial workspace release of `neotales-keepass` (`keepass/`) and `neotales-keepass-platform` (`keepass-platform/`).
- Bounded KDBX 3.0–4.1 reader/writer, async I/O wrappers, cancellation support, OTP helpers, XML round-trip fidelity tracking, and optional Windows DPAPI / Unix `mlock` platform adapters.
