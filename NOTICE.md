# NOTICE

This package (`xml_encoding` for Blood `v0.0.26`) is an independent port in the Blood
programming language inspired by the architecture, semantics, compatibility tables, and
specifications of **roxmltree** and **encoding_rs**, plus an original XPath 1.0 engine.

## Upstream Attributions

### 1. `roxmltree` (XML 1.0 Read-Only Tree DOM)
- **Original project:** `roxmltree` (`RazrFalcon/roxmltree`)
- **Upstream repository:** https://github.com/RazrFalcon/roxmltree
- **Upstream version studied:** `0.21.3`
- **Upstream commit SHA studied:** `0232b102be2e8956ea68ff16f55c839bbc980453` (2026-12-18)
- **Original author / copyright:** Copyright (c) 2018 Yevhenii Reizner (`<razrfalcon@gmail.com>`) and contributors
- **Original license:** `MIT OR Apache-2.0` (tree layout originally adapted from `causal-agent/ego-tree`, ISC)

### 2. `encoding_rs` (WHATWG Encoding Standard)
- **Original project:** `encoding_rs` (`hsivonen/encoding_rs`)
- **Upstream repository:** https://github.com/hsivonen/encoding_rs
- **Upstream version studied:** `0.8.44`
- **Upstream commit SHA studied:** `e89b7c3371bffe0c260c76a11f32b8a7b6adad4a` (2026-11-18)
- **Original author / copyright:** Copyright Mozilla Foundation (`Henri Sivonen <hsivonen@hsivonen.fi>` and contributors)
- **Original license:** `(Apache-2.0 OR MIT) AND BSD-3-Clause`

## WHATWG Encoding Standard Data Tables License (BSD 3-Clause)

The encoding index tables packed in `encoding/tables_sb.blood` and `encoding/tables_cjk.blood`
are derived from the WHATWG Encoding Standard data files (`indexes.json`, via `encoding_rs`),
which are redistributed under the following BSD 3-Clause License:

```text
Copyright © WHATWG (Apple, Google, Mozilla, Microsoft).

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Derivative Work Notice

- The Blood implementation code is licensed under the **Apache License, Version 2.0** (see `LICENSE`),
  together with the **BSD 3-Clause License** above for the derived WHATWG index tables.
- This is an independent community port to Blood `v0.0.26` (`caps: []`, `0 unsafe`) and is not
  affiliated with, endorsed by, or maintained by Yevhenii Reizner, Henri Sivonen, Mozilla Foundation,
  or WHATWG.
