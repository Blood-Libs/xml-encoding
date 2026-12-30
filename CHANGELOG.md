# Changelog

All notable changes to `xml_encoding` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-30

### Performance
- **WHATWG decoders (`encoding/decoder.blood`, `encoding/utf.blood`, `encoding/single_byte.blood`, `encoding/cjk.blood`, `encoding/tables_sb.blood`):**
  - Added direct one-shot decoder fast paths bypassing per-byte BOM state machines and streaming overhead across `UTF-8`, `UTF-16LE/BE`, `Windows-1252`, all single-byte tables, `Shift_JIS`, `GBK`, and `GB18030`.
  - Delegated `Windows-1252` decoding directly to Blood's SIMD exact-sized `std.text.from_windows_1252` / `std.text.push_windows_1252`.
  - Rewrote `UTF-16LE`/`UTF-16BE` decoding with 2-byte `load_u16_le`/`load_u16_be` stride, single-allocation `Bytes.write_spare` output, branch-minimal `(cu & 0xF800) != 0xD800` BMP detection, and inline surrogate-pair UTF-8 emission.
  - Added SIMD `std.bytes.find_non_ascii` chunked ASCII fast paths (`SpareWriter.push_bytes`), pure-ASCII bypasses, hoisted `[u8]` table slices (`tbl_u16_slice` / `tbl_map_ranges_slices`), inline 2-byte/4-byte `Shift_JIS`/`GB18030` decoding (zero `replay: Vec<u8>` allocation in one-shot `GB18030`), and proportional output pre-sizing.
- **Compact zero-copy XML DOM arena & single-pass parser (`xml_dom/types.blood`, `xml_dom/chars.blood`, `xml_dom/parser.blood`, `xml_dom/dom.blood`, `xml_dom/xpath_eval.blood`):**
  - Compacted `NodeRecord` from ~280 bytes (with 4 `str`/`Option<str>` fields and 7 `Option<u64>`s) to 72 bytes of `u32` indices/spans backed by `doc.source` and a single flat `doc.owned_text` arena for escaped/merged/entity text; compacted `AttrRecord` from ~120 bytes to a 40-byte `Copy` struct.
  - Eliminated duplicate full-document `source` cloning when no UTF-8 BOM is present and pre-sized `nodes`, `attributes`, `ns_bindings`, `open_stack`, `awaiting_subtree`, and reusable `pending_attrs` buffers proportionally to input length.
  - Added 256-entry `XML_NAME_CLASS`, `XML_TEXT_STOP`, and `XML_ATTR_STOP` tables for single-pass `[u8]` scanning, validation (catching illegal control bytes and `U+FFFE`/`U+FFFF` without `decode_char`), zero-alloc QName/close-tag matching, zero-alloc built-in entity decoding (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`), zero-copy unescaped attribute & text storage, and SIMD `std.bytes.find_byte` scanning for comments/CDATA/quotes.
  - Pre-allocated `Vec` results in `Node.descendants`, `Document.descendant_ids`, `Node.attributes`, and `Node.namespaces`, and avoided copying `NodeRecord` values during tree/XPath traversal.

### Infrastructure & Testing
- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native tests, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Added regression tests covering full 256-byte `Windows-1252` parity, >4 KiB multi-chunk streaming/one-shot equivalence (`Shift_JIS`, `GB18030`, `ISO-8859-2`, `UTF-16LE`), `GB18030` malformed 4-byte replays, compact DOM text/CDATA merging, `U+FFFE`/`U+FFFF` rejection, and DTD entity-owned spans.

## [0.1.0] - 2026-12-29

### Added
- Initial pure-Blood (`caps: []`, `0 unsafe`) release of `xml_encoding` targeting Blood `v0.0.26` (native x86_64/arm64 and freestanding `wasm32-unknown-unknown`).
- `xml_encoding.encoding`: WHATWG Encoding Standard decoders and encoders (UTF-8, UTF-16LE/BE, all 28 single-byte encodings + `x-user-defined` + `replacement`, Shift_JIS, EUC-JP, ISO-2022-JP, GBK, GB18030, Big5, EUC-KR) with streaming state and BOM sniffing.
- `xml_encoding.xml_dom`: Immutable XML 1.0 + Namespaces 1.0 arena DOM (`roxmltree`-inspired) with XML encoding autodetection, anti-billion-laughs protection, and XPath 1.0 engine.
