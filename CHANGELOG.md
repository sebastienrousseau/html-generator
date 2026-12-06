# Changelog

All notable changes to **html-generator** are recorded in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **The API docs move to docs.html-generator.co**, on Cloudflare Workers instead
  of GitHub Pages, through the shared `docs.yml` with `host: cloudflare`.
  `/` and `/html_generator` answer with a 301 to `/html_generator/index.html`, every
  page gets security headers, a missing page gets a 404 status, and
  doc.html-generator.co answers with a 301 to the same path on docs.html-generator.co.

## [0.0.16] - 2026-12-01

### Security

- **ammonia 4.2.5 or newer**, which fixes a mutation XSS that combined
  MathML and SVG. html-generator sanitizes with ammonia, so the
  requirement floor moves from `4.2.4` to `4.2.5`.
- **url 2.5.9** (RUSTSEC-2026-0592, stack overflow in `Url::origin()`
  on nested `blob:` URLs) and **rustix 1.1.6** (RUSTSEC-2026-0486,
  unsound xattr functions) in `Cargo.lock`. `url` arrives through
  ammonia; `rustix` only through the `tempfile` dev-dependency.

### Changed

- `log` 0.4.35, `toml` 1.2.1, `test-case` 3.4.1 and
  `taiki-e/install-action` 2.90.2, from Dependabot.

- **`scraper` 0.29.0** (from `0.27.0`) and **`comrak` 0.59** (from
  `0.56`) on the `wasm32` pipeline and the comparative benches.

- **`comrak` 1.1** (from `0.59`) on the `wasm32` pipeline and the
  comparative benches; the native pipeline still reaches `comrak` 0.59
  through `mdx-gen`.
- **`noyalib` pinned at `=0.0.63`** (from `=0.0.58`), `regex` 1.13.2,
  `taiki-e/install-action` 2.90.6 and `astral-sh/setup-uv` 10.4.0, from
  Dependabot.
- **`toml` 1.2.3** (from 1.2.1, with `toml_parser` 1.1.7) and
  **`comrak` 1.2.0** (from 1.1.0) in `Cargo.lock` (#111), and
  `taiki-e/install-action` 2.90.8 (#109), from Dependabot.
- **Coverage is measured with tarpaulin's `llvm` engine** instead of
  its default `ptrace` engine (`coverage-engine: llvm` in `ci.yml`).
  `ptrace` attributes lines through debug information, so a
  dependency-only update could start counting lines such as `impl`
  headers and move the Codecov number with no source change.
- **`fuzz/Cargo.lock` refreshed**: it still resolved html-generator
  0.0.12, with ammonia 4.1.4 and url 2.5.8 and the five advisories
  they carry. It now resolves 0.0.16, ammonia 4.2.5 and url 2.5.9,
  and `cargo audit -f fuzz/Cargo.lock` reports none.

### Tests

- **`tests/path_validation.rs`** pins what `markdown_file_to_html`
  accepts as a path: any `..` component is refused, in the input or
  the output path, even one that stays inside the starting directory;
  absolute paths, `.` components and names such as `a..b.md` pass. The
  check is a traversal ban, not containment under a root, so
  `euxis-commons`' `path::safe_join` (which accepts `a/../b.md` and
  refuses absolute paths) was not adopted in its place.

## [0.0.15] - 2026-11-01

### Changed

- **`mdx-gen` 0.0.7** (from `0.0.6`), bringing `comrak` `0.56.0` on the native Markdown pipeline (matching the `wasm32` pipeline) and the `1.89.0` MSRV floor.

## [0.0.14] - 2026-11-01

### Changed

- **The MSRV is now Rust 1.89.0** (was 1.88.0), the floor shared by the
  maintainer's Rust crates; the dependency graph alone still needs
  1.88.0. The README, CONTRIBUTING.md and the PR and bug templates move
  with `rust-version`, and `scripts/verify-release-versions.sh` now
  fails when any of them disagrees with it.
- **`noyalib` pinned at `=0.0.58`** (from `=0.0.56`), **`comrak` `0.56.0`**
  (from `0.55.0`), **`tokio` `1.54.1`**, **`serde_json` `1.0.154`**,
  **`toml` `1.1.8`**, and **`pulldown-cmark` `0.13.5`**.

### Security

- **ammonia 4.2.4** (was 4.2.1) for RUSTSEC-2026-0373 (case-sensitive CSS
  `url()` matching), RUSTSEC-2021-0157 (CSS `url()` values not escaped
  when the URL scheme left quotes alone), and RUSTSEC-2021-0158 (three
  SVG animation elements missing from the list that strips `href`
  targets). `Cargo.toml` now requires 4.2.4 at least.

## [0.0.12] - 2026-10-09

A security release: `noyalib` moves past RUSTSEC-2026-0333 and
`mdx-gen` past GHSA-xg9p-p4jc-c46g, the declared toolchain floor
becomes the one the dependency graph actually needs, and the open
Dependabot updates are folded in.

### Security

- **`noyalib` pinned at `=0.0.56`** (from `=0.0.37`) for
  RUSTSEC-2026-0333 (GHSA-4xcc-23fx-w2wj). Before 0.0.53, noyalib
  skipped most `ParserConfig` budgets on the typed deserialization path
  that `extract_front_matter_data` uses, so 591 bytes of YAML front
  matter (anchored sequences of aliases) were accepted and expanded to
  3.4 MB of JSON. Such front matter is now refused with
  `HtmlError::InvalidFrontMatterFormat`, and
  `tests/front_matter_budgets.rs` keeps it that way. Front matter
  within noyalib's default budgets parses as before. The pin stays
  exact (ADR 0005).
- **`mdx-gen` 0.0.6** (from 0.0.5) for GHSA-xg9p-p4jc-c46g. The
  native pipeline renders through `mdx-gen` with comrak's autolink
  extension on, and comrak 0.52, which `mdx-gen` 0.0.5 used, linked
  bare email addresses by recursing once per address: 3,000 of them in
  one paragraph overflowed a 512 KiB worker-thread stack and aborted
  the process, which no caller can catch. `mdx-gen` 0.0.6 requires
  comrak 0.55, which links them in a loop and also stops a URL
  followed by many `)` from taking quadratic time.
  `tests/autolink_stack.rs` renders that paragraph through
  `generate_html` on a 512 KiB thread; it aborts on 0.0.5 and passes
  on 0.0.6. The `wasm32` pipeline already used comrak 0.55 (#78).
  Neither pipeline sets comrak's `tagfilter` (deprecated in 0.55), so
  raw HTML handling is unchanged: with `allow_unsafe_html: false` (the
  default) `mdx-gen`'s ammonia pass strips it, as
  `tests/fixtures/xss_vectors.txt` checks.
- **`ammonia` 4.1.4 to 4.1.5**, the 4.1-line backport of the CSS
  sanitisation fix in 4.2.1 (#82).

### Changed

- **MSRV is 1.88.0** (declared as 1.80.0 until now). The locked graph
  has needed 1.88 since `mdx-gen` 0.0.5, so 0.0.11 could not build on
  anything older either; only the declaration changes. A new `msrv`
  job in `quality.yml` (and `make msrv`) builds the library on the
  declared toolchain, so the floor cannot drift again. With the floor
  at 1.88, two `map_or(true, ..)` calls become `is_none_or`.
- Dependencies: `comrak` 0.55 for the `wasm32` pipeline and the
  benches (#78); `indexmap` 2.14.2, `thiserror` 2.0.21, `toml` 1.1.6
  and `test-case` 3.4.0 (#82); the GitHub Actions group (#80).
  `Cargo.lock` is now lockfile format v4, which Cargo writes once the
  declared floor allows it.
- `ammonia` stays on 4.1. 4.2 moves to `html5ever` 0.40 and
  `cssparser` 0.38 while `scraper` 0.27, its latest release, stays on
  0.39 and 0.37, so taking it would ship two copies of the HTML parser
  stack.
- cargo-vet: comrak's and the patch releases' exemptions move to the
  new versions, Mozilla's imported audits now cover `shlex`, and the
  exemption baseline falls from 204 to 201. `mdx-gen` 0.0.6 is covered
  by an entry in `supply-chain/audits.toml`, not an exemption, and the
  comrak 0.52.0 exemption left with `mdx-gen` 0.0.5.

### Removed

- Waivers nothing matches any more: the RUSTSEC-2026-0173 ignore in
  `deny.toml` and `.cargo/audit.toml`, the RUSTSEC-2026-0235 ignore in
  `.cargo/audit.toml` (its crate left with `minify-html` in 0.0.10),
  and the `BSL-1.0` and `target-lexicon` licence entries.

### Fixed

- **The wasm smoke tests run in CI.** `tests/wasm_smoke.rs` was
  configured for browsers only, so `wasm-pack test --node` skipped all
  four and still passed. Once running, one expected raw `<button>`
  HTML to pass through, which the safe default (`allow_unsafe_html:
  false`) rightly drops; the test now asserts that. The wasm-build job
  fails if the suite is ever skipped again and runs clippy on the
  `wasm32` target, which also caught a lint in a `performance` test.
- The `taiki-e/install-action` comments in `quality.yml` named
  v2.87.4 while the pinned commit is v2.87.15; they now carry the bare
  tag, which Dependabot keeps current.
- `CHANGELOG.md` gains the 0.0.6 entry it shipped without, and a
  compare link for every version from 0.0.6 on.

## [0.0.11] — 2026-09-06

The repository-standard release: the layout, gates and documents every
crate in the family shares, plus the `noyalib` move that lets ssg carry
one copy instead of three.

### Changed

- **`noyalib` pinned at `=0.0.37`** (from `=0.0.28`). The pin stays
  exact; the version is the one the whole family converges on.
- **`build.rs` removed.** It enforced a Rust floor with a hand-written
  error message while `rust-version` in `Cargo.toml` already declares
  one and Cargo enforces it without a build script.
- **`Cargo.lock` is committed** and CI builds `--locked`, per the
  repository standard.

### Added

- **Fuzz harness** (`fuzz/`): `fuzz_markdown` drives the whole
  Markdown-to-HTML pipeline with every optional step on,
  `fuzz_front_matter` covers extraction, and `fuzz_accessibility`
  covers ARIA enrichment plus WCAG validation — the pass that rewrites
  markup by byte offset, where this crate's slice-boundary bugs have
  lived. A committed seed corpus and a `regressions/` directory replay
  on every push. 3.4 million cases across the three targets found
  nothing further.
- **`quality.yml`**, a second CI workflow holding the gates the shared
  pipeline does not cover: the coverage threshold, Miri, the fuzz build
  and corpus replay, the docs lint (markdownlint, codespell, REUSE),
  cargo-vet with an exemption ratchet, and release hygiene (version
  consistency, every example run, bench smoke, rustdoc with warnings
  denied). Nothing in this release is enforced only by a local `make`
  target.
- **Coverage gate at 98 % lines**, excluding `src/wasm.rs`. Tests for
  the math and diagram builder toggles and the two pipeline steps behind
  them lifted coverage from 97.7 % to 98.1 %. The exclusion is argued in
  `DEVELOPMENT.md` rather than assumed: `wasm.rs` is `#[wasm_bindgen]`
  glue for `wasm32` targets that a native coverage run cannot execute,
  and it is verified by `tests/wasm_smoke.rs` under `wasm-pack`.
- Repository standard layout: `DEVELOPMENT.md`, `docs/ARCHITECTURE.md`,
  `docs/adr/`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md`, `SECURITY.md`,
  `SUPPORT.md`, `AGENTS.md`, `CITATION.cff`, `KEYS.asc`, `REUSE.toml`
  (REUSE 3.3 compliant, 1,426 files), `rust-toolchain.toml`,
  `.devcontainer/`, `.pre-commit-config.yaml`, `.codespellrc`,
  `.markdownlint.yaml`, issue and PR templates.
- `scripts/verify-release-versions.sh`: every version-bearing file is
  checked against `Cargo.toml` before a tag exists.
- `supply-chain/`: cargo-vet with the family's import registries and a
  trust entry for `noyalib`, plus an exemption baseline the CI ratchet
  cannot exceed.
- **README rewritten** to the family's structural template, with every
  code block a doctest that runs in CI.

### Removed

- `.deepsource.toml`, configuration for a service the family does not
  use.

## [0.0.10] — 2026-08-11

### Changed

- **The HTML minifier is native.** `minify-html` is replaced by
  `src/minifier.rs`, a single-pass minifier written for this crate's
  output. The dependency graph loses roughly 1,300 lines of lockfile
  (#65).

## [0.0.9] — 2026-08-11

A dependency release, consolidated in #63. No library change.

## [0.0.8] — 2026-08-04

A dependency release, consolidated in #61: `comrak` 0.50 → 0.54,
`mdx-gen` 0.0.2 → 0.0.5, `noyalib` 0.0.15 → 0.0.17, and the
minor-and-patch group. GitHub Actions bumps are grouped into one
Dependabot PR from this release on. No library change.

> These three releases shipped without changelog entries at the time;
> they are reconstructed here from the merge history rather than left
> as a gap, and no content is invented beyond what those commits did.

## [0.0.7] — 2026-07-25

### Fixed (security)

- **`allow_unsafe_html: false` is enforced again on native targets.**
  `mdx-gen` 0.0.2 unconditionally forces comrak's `render.r#unsafe = true`
  on the options it receives, so the "safe" default silently passed raw
  HTML — including `<script>` — straight through. comrak gives `escape`
  precedence over `r#unsafe`, so the pipeline now sets
  `render.escape = !allow_unsafe_html` (on both the block and inline
  renderers); untrusted raw HTML is entity-escaped regardless of the
  mdx-gen override.
- **Crate-generated HTML is tunnelled past the escaper.** `:::class`
  block wrappers and image-class `<img>` tags are trusted crate output;
  each is replaced by an opaque U+FFFC-delimited sentinel before the
  escaping render and restored afterwards (unwrapping comrak's paragraph
  for block-level `<div>`s). Tunnelled fragments are always built from
  `\w+`-validated class names and `escape_html`'d attributes, so a forged
  sentinel can only surface safe crate HTML — never user-authored HTML.

### Changed

- **YAML parsing migrated to `noyalib`.** The previously inlined
  `src/yaml/` snapshot is replaced by a dependency on `noyalib`
  (`=0.0.15`, `default-features = false`, `features = ["std"]`).
  Front-matter extraction behaviour is unchanged; the inlined
  parser is retired so security/perf fixes flow through one
  upstream crate instead of being maintained twice.

### Security (dependencies)

- Remediated RUSTSEC advisories: `ammonia` → 4.1.4 (RUSTSEC-2026-0193,
  -0213), `crossbeam-epoch` → 0.9.20 (RUSTSEC-2026-0204), and
  `plist` → 1.10.0 which pulls `quick-xml` → 0.41.0 transitively via
  `syntect` (RUSTSEC-2026-0194, -0195); `anyhow` → latest.

### Dependencies

Absorbed Dependabot bumps from PRs #43 and #45:

- `scraper` 0.26.0 → 0.27.0 (pulls in `cssparser` 0.37.0 +
  `selectors` 0.38.0)
- `regex` 1.12.3 → 1.12.4 (compile-time perf for large char
  classes; transitive `regex-syntax` 0.8.10 → 0.8.11)
- `serde_json` 1.0.149 → 1.0.150 (reject non-string enum object
  keys)
- `log` 0.4.29 → 0.4.32 (transitive; `Value` → string conversions
  on `kv + std`)
- `tokio` 1.52.1 → 1.52.3 (transitive; mpsc `len()` underflow
  fix + `OwnedPermit::release()` receiver-notify fix)
- `pulldown-cmark` 0.13.3 → 0.13.4 (transitive; `TightParagraph`
  panic fix)

Supersedes Dependabot PRs #43 and #45.

## [0.0.6] - 2026-06-22

### Changed

- **The inlined `src/yaml/` module is replaced by a `noyalib`
  dependency**, a pure-Rust YAML serde implementation under
  `#![forbid(unsafe_code)]`, which drops the unmaintained YAML chain.
- Dependencies: `scraper` 0.26 to 0.27 (#43), the minor-and-patch group
  (#45), `toml` 0.8 to 1.1 (#41), `actions/setup-node` 4 to 6 (#39).
- CI moves to the shared `sebastienrousseau/pipelines` workflows, and a
  tag-triggered `release.yml` publishes to crates.io.

### Fixed

- The documentation site's root redirect points at `/html_generator/`
  (the library identifier) rather than `/html-generator/`, which 404ed.

> This release shipped without a changelog entry; it is reconstructed
> from the v0.0.6 release page and the commits between v0.0.5 and
> v0.0.6, and nothing is added beyond what they record.

## [0.0.5] — 2026-04-29

### Added (capability)

- **Server-side LaTeX → MathML.** New `enable_math` config flag and
  `html_generator::math::convert_math` post-processor convert `$..$`
  and `$$..$$` spans to native `<math>` elements via
  `pulldown-latex`. Pure server-side; browsers render MathML without
  JS. Parse errors are encoded inline as `<merror>` markers rather
  than failing the build. Gated behind the `math` feature (on by
  default; turn off with `--no-default-features` for a smaller binary).
- **Mermaid diagram passthrough.** New `enable_diagrams` config flag
  and `html_generator::math::rewrite_mermaid_blocks` post-processor
  rewrite `\u{60}\u{60}\u{60}mermaid` fenced blocks from
  `<pre><code class="language-mermaid">` to `<pre class="mermaid">`
  so the standard client-side mermaid.js bundle picks them up. No
  server-side rendering — diagram source flows through verbatim.
- **WebAssembly target.** New `wasm` feature exposes three
  JS-friendly entry points via `wasm-bindgen`: `generateHtml`,
  `generateHtmlFullDocument`, `generateHtmlWithOptions`. Build with
  `cargo build --target wasm32-unknown-unknown --features wasm
  --no-default-features` or `wasm-pack build --target web --features
  wasm --no-default-features`. `[lib] crate-type` set to
  `["cdylib", "rlib"]` so wasm-pack produces a usable bundle.
  `[package.metadata.wasm-pack.profile.release]` passes
  `--enable-bulk-memory --enable-nontrapping-float-to-int` to
  wasm-opt because current rustc emits those instructions and the
  bundled wasm-opt rejects them by default. The WASM build path
  delegates to `comrak` directly because `mdx-gen` pulls in `tokio`
  (which pulls in `mio`) unconditionally and `tokio` doesn't
  compile to `wasm32-unknown-unknown`. Trade-off: WASM loses
  `mdx-gen`'s `:::class` blocks, image-class syntax, and `syntect`
  syntax highlighting; everything else (CommonMark + GFM, ARIA,
  TOC, JSON-LD, math, mermaid) renders identically. Measured
  shipping size after `wasm-opt -Os`: **5.8 MB raw / 2.0 MB
  gzipped** with math, **5.7 MB / 1.96 MB** without. Smoke tests
  live in `tests/wasm_smoke.rs` and run under `wasm-pack test
  --node --features wasm`; CI's `wasm-build` job exercises this on
  every push.
- **Comparative benchmarks.** New `benches/competitors.rs` runs the
  same realistic 8 KB blog-post payload through `html-generator`,
  `comrak`, and `pulldown-cmark` so the README can cite measured
  numbers, not estimates. Numbers (Apple M-series, `cargo bench
  --bench competitors --quick`):
  * `pulldown-cmark` parse only: **45 µs**
  * `comrak` parse only: **172 µs**
  * `html-generator` full pipeline: **2.09 ms**
  Pure parsers are faster but produce raw HTML you still need to
  post-process; the html-generator number includes ARIA, TOC,
  JSON-LD, and minification in one pass.

### Examples

- New `examples/math_and_diagrams.rs` covers four cases: inline +
  display LaTeX, currency-style `$5` left untouched, mermaid block
  rewrite, and both at once.



The first release after the public `0.0.4` ship on crates.io. Everything
below is hardening on top of the published `0.0.4` and is **not** yet
on the registry — `cargo install html-generator` continues to resolve
to `0.0.4` until this version is published.

### Performance

- Bench profile gets explicit `opt-level = 3` + fat LTO. The release
  profile had been `opt-level = "z"` (size-optimised) and
  `cargo bench` inherited it; benchmarks were measuring a size-tuned
  binary, not realistic throughput. This single change took
  `generate_html` on a trivial input from **421 µs → 117 µs** before
  any code changes.
- Per-handler fast-paths in `add_aria_attributes`. Every
  `add_aria_to_*` now short-circuits via `str::contains` (SIMD-backed
  via stdlib `memchr`) before any html5ever parse. A realistic 8 KB
  blog-post markdown skips 7 of the 9 ARIA parses; pipeline drops
  from **6.16 ms → 2.58 ms** (−58%).
- `escape_html` gains a SIMD short-circuit before entering the regex
  engine — zero-alloc on the typical no-escape input.
- mdx-gen `Options` is now memoised in a `Lazy<Options<'static>>` and
  cloned per call; only the runtime-varying fields (unsafe HTML,
  syntax theme) mutate. `add_custom_classes` and
  `process_images_with_classes` return `Cow<'_, str>` so a markdown
  document with no `:::class` or image-class syntax allocates nothing.
- `generate_id` walks the input once instead of three times. Three
  intermediate allocations → one per heading.
- `remove_invalid_aria_attributes` is offset-based via `DomReplacer`
  with a no-op fast path when every attribute is already valid.
  `O(n²)` → `O(n)` on element-heavy documents.
- Nine hot-path `Html::parse_document` calls swapped for
  `Html::parse_fragment` (the input is a fragment; document parsing
  was synthesising an unnecessary `<html><head><body>` wrapper).
- Compact JSON-LD output (`serde_json::to_string` instead of
  `to_string_pretty`).

- `add_aria_attributes` skips the post-pipeline
  `remove_invalid_aria_attributes` parse when the input contains no
  `aria-*` substring (cheapest possible byte-scan). The slow path
  still runs when a user supplied raw HTML with `allow_unsafe_html:
  true` could carry invalid attributes. Realistic 8 KB markdown:
  **2.58 ms → 2.04 ms (−21%)**. Trivial input is now mdx-gen-bound
  (html5ever cost is negligible on a 30-byte string); breaking past
  the trivial floor would require a different markdown engine, not
  an ARIA refactor — out of scope for v0.0.5.

**Throughput on the trivial `generate_html` bench: 2 374 → 10 316
msg/sec (4.35×). Realistic 8 KB markdown: 162 → 490 msg/sec (3.0×).**
Scorecard methodology and per-bench measurements recorded in commit
`8fcfd7c`; final fast-path measured in `e522d38`.

### Security

- `validate_file_path` now rejects NUL bytes — closes a C-string
  smuggling vector on Unix where path-string handling silently
  truncates at the first `\0`.
- ARIA IDs are deterministic. The previous implementation generated
  `dialog-desc-{uuid::Uuid::new_v4()}` and `aria-{uuid}` per call,
  so the same Markdown produced different HTML on every run. Per
  call ID counters give byte-identical output for byte-identical
  input. The `uuid` dependency was dropped entirely.
- Dropped `RUSTSEC-2025-0068` from the `cargo-audit` and `cargo-deny`
  ignore lists. The advisory targets `serde_yml@0.0.12` (which links
  the unsafe `libyml` C library); after renaming our vendored copy
  from `serde_yml` to `yaml_safe` the name collision evaporated, so
  the ignore is no longer masking anything.
- All commits are signed (ED25519); every commit message carries the
  `Assisted-by:` trailer per the Linux kernel coding-assistants
  standard.

### Changed

- Vendored YAML implementation renamed from `serde_yml` to
  `yaml_safe` (re-imported from
  `/Users/seb/Code/Public/Rust/yaml_safe@0.1.0`) and then **inlined**
  into `src/yaml/` as a private module. `forbid(unsafe_code)`
  preserved; API surface unchanged at the parent-crate boundary; one
  call site (`src/utils.rs::parse_yaml_to_map`). The intermediate
  `crates/yaml_safe/` separate-crate path-dep is gone; `serde` and
  `indexmap` now appear as direct `[dependencies]` of html-generator.
  This unblocks `cargo publish --dry-run` (which rejects path deps
  without `version =`) without taking on any registry dependency on
  the unsound `serde_yml`. Upstream of record remains the standalone
  `yaml_safe` repo — fixes flow there first and are mirrored in by
  re-vendoring.
- `accessibility::Error` now converts cleanly to `HtmlError` via
  `From`. `?` composes across module boundaries without explicit
  `.map_err`. No public signatures changed.
- Static compile-time regex/selector patterns now panic with a clear
  message on parse failure instead of silently disabling features
  via `.ok()`. A typo in a static pattern fails loudly at first use.
- `generate_id` is single-pass; the now-unused
  `CONSECUTIVE_HYPHENS_REGEX` static is removed.
- `DomReplacer::apply` uses `sort_by_key(Reverse(_))` per
  `clippy::unnecessary-sort-by` (Rust 1.95+).

### Removed

- `uuid` runtime dependency (was only used for non-deterministic
  ARIA ids; replaced with deterministic counters).
- `tempfile` from `[dependencies]` — was only used in tests and
  benches; moved to `[dev-dependencies]`.
- Duplicate `performance::generate_html` (one-line wrapper around
  `generator::markdown_to_html_with_extensions`); use
  `generator::generate_html` instead.
- Unused `HtmlError::Minification { message, size, source }` variant
  (only the `MinificationError(String)` form was ever constructed).

### Fixed

- `validate_file_path`'s `#[cfg(not(test))]`-gated test was nested
  inside a `#[cfg(test)]` module — it was never compiled. Removed
  the dead gate; added live tests for absolute-path acceptance and
  NUL-byte rejection.
- `read_input` and `write_output` factored into testable
  `read_all_from_reader<R: Read>` and `write_all_to_writer<W: Write>`
  helpers so stdin and writer-failure paths are covered without
  subprocess tests.

### CI gates

- New `codecov.yml` enforces a coverage floor: project ≥95% (1%
  threshold), patch ≥90% (1% threshold). The `coverage-exclude`
  glob the workflow passes to tarpaulin is mirrored as the
  Codecov `ignore` list so the two sources agree on the
  denominator.

### Tests + coverage

- New `tests/unit_coverage.rs` — 58 tests covering every front-matter
  variant, builder option, full-document wrapping, fragment language
  injection, Writer destinations, every `From<accessibility::Error>`
  variant, `DomReplacer` direct cases (fast path, shorthand fallback,
  last-resort, duplicate snippets), checkbox vs option input labels,
  tooltip attachment, modal `aria-describedby` reuse, fast-path
  regressions.
- New `generate_html_realistic` criterion benchmark on an ~8 KB blog
  post payload — establishes a regression gate for realistic-document
  throughput.
- Determinism regression test in `tests/integration_tests.rs`
  asserts byte-identical output across two consecutive calls.
- **Line coverage: 91.10% → 98.04%** (`cargo llvm-cov`); Codecov
  project 95.78%, patch 93.90%.

### CI

- Fixed a five-day-long invisible CI failure: `ci.yml` was passing
  `all-features: true` to `pipelines/.github/workflows/rust-ci.yml@main`,
  which declares no such input. The workflow exited with
  `startup_failure` rather than a check failure on the PR, so the
  branch was passing review checks while no jobs were actually
  running. Removed the bad input.
- Tarpaulin coverage scoping. The reusable workflow's
  `coverage-exclude-packages` cannot reach a path-only dependency
  (vendored `crates/yaml_safe/` is not a workspace member). Switched
  to file-glob exclusion (`tests/*,benches/*,examples/*,build.rs,src/yaml/*`)
  which catches the vendored YAML tree regardless of how it's wired
  in (separate crate or inlined module). This took the
  codecov/project gate from `53.76% (-33.15%)` to `95.78% (+8.87%)`
  in one commit; the same glob still applies post-inline since
  `src/yaml/*` is the new home of the same code.
- New `[profile.bench]` section in `Cargo.toml` (see Performance).

### Internal — not user-visible

- `chore(fmt)` of the vendored YAML tree (was `crates/serde_yml/`,
  then `crates/yaml_safe/`, now inlined as `src/yaml/`) under
  workspace rustfmt rules. Isolated as its own commit per blame
  hygiene.
- `DEFAULT_SYNTAX_THEME` constant now actually used — three call
  sites that hardcoded `"github"` route through the constant.
- `Cargo.lock` transitive auto-bumps (e.g. `jiff` 0.2.23 → 0.2.24).

### Deferred to a later release

- **`mdx-gen` 0.0.4 upgrade.** Tracked as a separate effort. The
  release added `MarkdownOptions::validate()` (which rejects the
  existing default `syntax_theme = "github"`), native `:::warning`
  recognition that competes with `add_custom_classes`, and a hardened
  sanitiser that strips arbitrary `class` attributes. ~10 test
  rewrites required; out of scope for this release. See the close
  comment on PR #37.

## [0.0.4] — 2026-04-04

First public release on crates.io after a six-month iteration on
unreleased branches.

### Added

- HTML5 semantic element builders (`Article`, `Section`, `Nav`,
  `Aside`, `Template`) with built-in ARIA support (closes #25).
- Bundled emoji data via `include_str!` so emoji-to-ARIA-label
  mapping works without filesystem access. Override path via
  `HTML_GENERATOR_EMOJI_DATA` environment variable retained.
- `ammonia`-backed sanitisation when `allow_unsafe_html=true`
  combined with `sanitize_html=true`.
- Full HTML5 document wrapping (`generate_full_document`) — output
  is wrapped in `<!DOCTYPE html><html lang="…"><head>…</head><body>…</body></html>`
  with title extracted from the first `<h1>`.
- Diagnostics pipeline: `generate_html_with_diagnostics` returns
  `HtmlOutput { html, diagnostics }` so callers can inspect which
  post-processing steps degraded.
- Async generation (`async_generate_html`) behind the `async`
  feature flag.
- DOM-aware `replace_element` (`DomReplacer`) replacing brittle
  string-replacement code.
- Configurable emoji loader, relaxed input path validation,
  `[[TOC]]` placeholder, and unified pipeline.
- 13 branded examples and a complete README rewrite.

### Changed

- Manual front-matter parsers replaced with a single delimiter-aware
  extractor that supports YAML (`---`), TOML (`+++`), and JSON
  (`{ … }`).
- Migrated to `comrak` 0.50 and `minify-html` 0.18.
- Image CDN migrated from `kura.pro` to `cloudcdn.pro`.

## [0.0.3] — 2024-12-29

Iterative comrak compatibility track. Incremental upgrades of the
`comrak` dependency from 0.32 → 0.35 with associated minor fixes.

## [0.0.2] — 2024-12-01

Second pre-release iteration.

## [0.0.1] — 2024-10-07

Initial public release.

[0.0.16]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.15...v0.0.16
[0.0.15]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.14...v0.0.15
[0.0.14]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.13...v0.0.14
[0.0.12]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.11...v0.0.12
[0.0.11]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.10...v0.0.11
[0.0.10]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.9...v0.0.10
[0.0.9]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.8...v0.0.9
[0.0.8]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/sebastienrousseau/html-generator/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/sebastienrousseau/html-generator/releases/tag/v0.0.5
[0.0.4]: https://github.com/sebastienrousseau/html-generator/releases/tag/v0.0.4
[0.0.3]: https://github.com/sebastienrousseau/html-generator/releases/tag/v0.0.3
[0.0.2]: https://github.com/sebastienrousseau/html-generator/releases/tag/v0.0.2
[0.0.1]: https://github.com/sebastienrousseau/html-generator/releases/tag/v0.0.1
