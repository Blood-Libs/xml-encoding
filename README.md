# `xml_encoding`

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/xml-encoding@v0.1.0 --name xml_encoding` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, `wasm32-unknown-unknown`-compatible) Web/ETL foundation library combining two missing pillars of the Blood standard ecosystem:

1. **`xml_encoding.xml_dom`** — Immutable arena-backed **XML 1.0 + Namespaces 1.0 DOM** (inspired by [`RazrFalcon/roxmltree`](https://github.com/RazrFalcon/roxmltree)) + practical **XPath 1.0 engine**, directly integrated with `xml_encoding.encoding` to parse non-UTF-8 XML payloads (e.g., ISO-8859-1 / Windows-1252 Brazilian NF-e / NFS-e, UTF-16LE/BE, Shift_JIS, GB18030) straight from `[u8]`.
2. **`xml_encoding.encoding`** — Complete **WHATWG Encoding Standard** implementation (inspired by [`hsivonen/encoding_rs`](https://github.com/hsivonen/encoding_rs)), covering all 40 WHATWG encodings, all 228 official label aliases, BOM sniffing, streaming state-preserving decoding across arbitrary chunk boundaries, and encoding with HTML numeric character reference (`&#NNNN;`) fallback.

## Installation

Add `xml_encoding` as a Git or local path dependency in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep { name: "xml_encoding", source: .Git { url: "https://github.com/blood-libs/xml-encoding.git", tag: "v0.1.0" } }
    ]
}
```

Or via `blood pkg add` once hosted on Git:

```sh
blood pkg add github:<owner>/xml-encoding@v0.1.0
```

## Quick Examples

### 1. Parsing an ISO-8859-1 Brazilian NF-e XML and Querying with XPath 1.0

```blood
let doc = xml_encoding.xml_dom.Document.parse_bytes(iso_8859_1_nfe_bytes)?

// Strict namespace-bound XPath 1.0 query
let ctx = xml_encoding.xml_dom.XPathContext.new()
    .with_namespace("nfe", "http://www.portalfiscal.inf.br/nfe")

let chave = doc.xpath_string_with("//nfe:NFe/nfe:infNFe/@Id", ctx)?
let produtos = doc.xpath_strings_with("//nfe:det/nfe:prod/nfe:xProd/text()", ctx)?

// Or default-namespace binding for concise unprefixed paths
let def_ctx = xml_encoding.xml_dom.XPathContext.new()
    .with_default_namespace("http://www.portalfiscal.inf.br/nfe")
let total = doc.xpath_number("sum(//*:det/*:prod/*:vProd)")?
```

### 2. Ergonomic DOM Navigation (`roxmltree`-style)

```blood
let doc = xml_encoding.xml_dom.Document.parse("<root xmlns='urn:a'><item id='1'>Olá</item></root>")?
let root = doc.root_element()
if root.first_element_child() is .Some(item) {
    let id = item.attribute("id")           // .Some("1")
    let txt = item.text()                   // .Some("Olá")
    let name = item.tag_name()              // ExpandedName { ns: .Some("urn:a"), local: "item" }
    let all = item.descendant_text()        // "Olá"
}
```

### 3. WHATWG Streaming Decoding & HTML NCR Encoding

```blood
let enc = xml_encoding.encoding.Encoding.for_label("ISO-8859-1") ?? xml_encoding.encoding.UTF_8
let dec = enc.new_decoder()
let out: str = ""
let _ = dec.decode_chunk(chunk1, false, mut out)
let _ = dec.decode_chunk(chunk2, true, mut out)

// Encode with WHATWG HTML numeric character reference fallback (`&#NNNN;`)
let html_bytes = xml_encoding.encoding.WINDOWS_1252.encode_html("Café € 😀")
// -> Windows-1252 bytes for "Café € &#128512;", had_unmappable == true
```

## Parity & Coverage Tables

### Module 1: `xml_encoding.xml_dom` vs `roxmltree` (`0.21.3`)

| Feature | Status | Notes |
|---|---|---|
| Flat arena DOM (`Document`, `NodeId`, `Node`, `NodeType`) | Complete | `Root`, `Element`, `Text`, `Comment`, `PI`; `next_subtree` O(1) skip |
| Tree traversal (`parent`, `first_child`, `last_child`, `prev/next_sibling`, `children`, `descendants`, `ancestors`) | Complete | Zero-copy `@derive(Copy) Node { doc: view Document, id: NodeId }` + direct `NodeId` methods |
| XML 1.0 Namespaces (`xmlns`, `xmlns:p`, inheritance, shadowing, unbinding `xmlns=""`, `xml:` reserved rules) | Complete | Full duplicate expanded-attribute & reserved URI validation |
| XML declaration (`version`, `encoding`, `standalone`) | Complete | Integrated with `xml_encoding.encoding` for `Document.parse_bytes` |
| CDATA, Comments, Processing Instructions | Complete | Adjacent text+CDATA coalescing; `--` comment check; PI whitespace rule (`0232b10`) |
| Built-in entities & numeric refs (`&#...;`, `&#x...;`) | Complete | XML 1.0 §2.11 line-ending & §3.3.3 attribute whitespace normalization |
| `<!DOCTYPE>` & anti-billion-laughs protection | Complete | Disabled by default (`allow_dtd: false`); depth, expansion count, output byte & cycle guards |
| Anti-DoS limits (`nodes_limit`, `max_depth`, `max_attributes_per_element`, `max_total_attributes`, `max_namespaces`) | Complete | Configurable via `ParsingOptions` |
| Typed errors with `TextPos { line, col, byte_offset }` | Complete | 1-based line & Unicode scalar column, CRLF-aware |
| External entity callback (`EntityResolver`) | Intentionally omitted | Pure `caps: []` security posture (external entity loading disabled by design) |

### XPath 1.0 Engine (`xml_encoding.xml_dom`)

| Category | Supported Features |
|---|---|
| Paths & Wildcards | `/a/b`, `a/b`, `//tag`, `a//b`, `.`, `..`, `*`, `ns:*`, `*:local`, `@attr`, `@ns:attr`, `@*` |
| Axes | `child::`, `descendant::`, `descendant-or-self::`, `parent::`, `ancestor::`, `ancestor-or-self::`, `following-sibling::`, `preceding-sibling::` (proximity-ordered predicates), `self::`, `attribute::` |
| Node Tests | Name, QName, `*`, `ns:*`, `*:local`, `text()`, `node()`, `comment()`, `processing-instruction()`, `processing-instruction('target')` |
| Predicates & Operators | `[1]`, `[last()]`, `[position() > 1]`, chained `[p1][p2]`, filter `(//tag)[1]`, union `\|`, `or`, `and`, `=`, `!=`, `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, `div`, `mod`, unary `-`, §3.7 keyword disambiguation |
| Functions (25) | `last()`, `position()`, `count()`, `name()`, `local-name()`, `namespace-uri()`, `string()`, `concat()`, `starts-with()`, `contains()`, `substring-before()`, `substring-after()`, `substring()`, `string-length()`, `normalize-space()`, `translate()`, `boolean()`, `not()`, `true()`, `false()`, `number()`, `sum()`, `floor()`, `ceiling()`, `round()` |
| Namespace Context | Strict `XPathContext.with_namespace(p, uri)`, `with_default_namespace(uri)`, `with_ignore_namespaces(true)` |

### Module 2: `xml_encoding.encoding` vs `encoding_rs` (`0.8.44`)

| Feature | Status | Notes |
|---|---|---|
| Label resolution (`Encoding.for_label`, `for_label_bytes`, `for_label_no_replacement`) | Complete | All 228 official WHATWG aliases with ASCII whitespace trimming & case folding |
| BOM sniffing (`for_bom`, `decode`, `decode_with_bom_removal`, `decode_without_bom_handling`) | Complete | UTF-8 (`EF BB BF`), UTF-16LE (`FF FE`), UTF-16BE (`FE FF`), streaming-safe across 1-byte splits |
| UTF-8, UTF-16LE, UTF-16BE | Complete | Maximal-subpart `U+FFFD` replacement, surrogate pair assembly & unpaired surrogate recovery |
| Single-byte WHATWG (all 28 + `x-user-defined` + `replacement`) | Complete | Exact 128-entry WHATWG tables (`windows-1250..1258`, `windows-874`, `ISO-8859-2..16`, `KOI8-R/U`, `macintosh`, `x-mac-cyrillic`, `IBM866`) |
| CJK (`Shift_JIS`, `EUC-JP`, `ISO-2022-JP`, `GBK`, `GB18030`, `Big5`, `EUC-KR`) | Complete | Full WHATWG decode + encode tables (incl. JIS0212, CP949 Hangul, Big5 astral Plane 2 + combining pairs, GB18030-2022 overrides & 4-byte full Unicode) |
| Streaming `Decoder` | Complete | Proven byte-by-byte == 3-byte chunk == one-shot invariant across UTF, single-byte, BOM, and CJK |
| Encoders (`encode`, `encode_html`, `encode_strict`) | Complete | `?` fallback in `encode`, `&#NNNN;` HTML NCR fallback in `encode_html`, typed `UnmappableError` in `encode_strict` |

## Known Limitations / Differences from Upstream

1. **XPath 1.0 Phase-2 items:** `following::`, `preceding::`, and `namespace::` axes, external variable bindings (`$var`), and the `id()` / `lang()` functions are not yet implemented.
2. **UTF-16 encoding behavior:** `UTF_16LE.encode()` and `UTF_16BE.encode()` produce actual UTF-16LE / UTF-16BE code units (including surrogate pairs) for practical ETL/XML round-tripping, whereas `encoding_rs` falls back to UTF-8 for web-form compatibility (`output_encoding()` still reports `UTF_8` per WHATWG).
3. **CJK encoding lookup speed:** Compact packed base-64 tables (~194 KB total) prioritize small source footprint and fast Blood compilation over the multi-megabyte fast-encode lookup matrices optional in `encoding_rs`. Decoding is O(1) / O(log N) everywhere.
4. **No SIMD / FFI:** Strictly pure Blood (`caps: []`, `0 unsafe`), portable across native targets and `wasm32-unknown-unknown`.

## Validation

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `roxmltree` 0.21.3 + `encoding_rs` 0.8.44 using identical fixtures, identical FNV-1a 64-bit output checksums (`16524075912614515572`), ABBA interleaving, and `5×` liveness gates. Full harness and all 14 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Decode 4 legacy buffers (246 KiB total: Windows-1252, Shift_JIS, GB18030, UTF-16LE) to UTF-8 and parse/traverse a 221 KiB namespaced XML 1.0 document (2,001 elements, CDATA, entities).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.784 ms/call | 1.249 ms/call | Rust 1.43× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 6592 KiB | 4168 KiB | 58% |
| **Native ELF binary** (stripped release) | 417.6 KiB | 533.0 KiB | -22% |
| **Release build time** (cold) | 2.7s | 6.7s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 3.509 ms/call | 1.395 ms/call | Rust 2.51× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 159.5 KiB / **82.4 KiB** | 263.2 KiB / 162.8 KiB | -49% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 135.1 KiB / **79.0 KiB** | 225.0 KiB / 155.1 KiB | -49% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (0.93s) | — | 0 failed, 0 refused |

> **Honest note:** Against Firefox's hand-tuned SIMD `encoding_rs` + `roxmltree`, zero-`unsafe` Blood stays within 1.43× natively (`1.784 ms` vs `1.249 ms`) and 2.51× in WASM32, with a 49% smaller gzipped WASM (`79.0 KiB` vs `155.1 KiB`).
<!-- blood-libs:benchmarks:end -->

## License & Credits

Licensed under the **Apache License, Version 2.0** (`LICENSE`), with WHATWG Encoding Standard index tables under the **BSD 3-Clause License**. See [`NOTICE.md`](NOTICE.md) for full upstream attributions (`RazrFalcon/roxmltree`, `hsivonen/encoding_rs`, and WHATWG).
