# Software van derden in Voltdeck

Voltdeck (© KA Development) gebruikt de onderstaande opensourceprojecten. Hun licenties
blijven van toepassing op die onderdelen. Deze lijst wordt gemaakt met
`python scripts/licenses.py` uit de crates en npm-pakketten die in de app terechtkomen.

Lettertypen: Barlow en Barlow Semi Condensed (Jeremy Tribby), SIL Open Font License 1.1.

Protocolkennis (geen code overgenomen): Solaar en de Linux-kernel (HID++), HeadsetControl,
eh-fifty (MIT, ASTRO A50), SDL (controllerdatabase, zlib).

## Rust-crates

**(MIT OR Apache-2.0) AND Unicode-3.0** (1): unicode-ident 1.0.27

**0BSD OR MIT OR Apache-2.0** (1): adler2 2.0.1

**Apache-2.0** (2): sync_wrapper 1.0.3, tao 0.38.0

**Apache-2.0 / MIT** (1): fnv 1.0.7

**Apache-2.0 AND ISC** (1): ring 0.17.14

**Apache-2.0 AND MIT** (1): dpi 0.1.2

**Apache-2.0 OR ISC OR MIT** (2): hyper-rustls 0.27.11, rustls 0.23.49

**Apache-2.0 OR MIT** (32): atomic-waker 1.1.2, bit-set 0.11.1, bit-vec 0.10.2, const-oid 0.10.3, ctor 1.0.15, equivalent 1.0.3, fastrand 2.5.0, global-hotkey 0.8.0, idna_adapter 1.2.2, indexmap 1.9.3, indexmap 2.15.0, muda 0.22.3, pin-project-lite 0.2.19, rustc-hash 2.1.5, tauri 2.13.1, tauri-codegen 2.8.1, tauri-macros 2.8.1, tauri-plugin-dialog 2.9.0, tauri-plugin-fs 2.8.0, tauri-plugin-global-shortcut 2.4.1, tauri-plugin-single-instance 2.5.5, tauri-plugin-updater 2.14.1, tauri-runtime 2.13.1, tauri-runtime-wry 2.14.0, tauri-utils 2.11.1, utf8_iter 1.1.0, utf_types 1.0.0, uuid 1.29.3, window-vibrancy 0.8.1, wry 0.58.2, zeroize 1.9.2, zeroize_derive 1.5.0

**BSD-2-Clause** (1): arrayref 0.3.9

**BSD-3-Clause** (5): alloc-no-stdlib 3.0.0, alloc-stdlib 0.3.0, subtle 2.6.1, tiny-skia 0.11.4, tiny-skia-path 0.11.4

**BSD-3-Clause AND MIT** (1): brotli 9.1.6

**BSD-3-Clause OR Apache-2.0** (2): moxcms 0.8.2, pxfm 0.2.2

**BSD-3-Clause/MIT** (1): brotli-decompressor 6.4.2

**CC0-1.0 OR MIT-0 OR Apache-2.0** (2): constant_time_eq 0.6.2, dunce 1.0.5

**ISC** (2): rustls-webpki 0.103.17, untrusted 0.9.0

**MIT** (53): bytes 1.12.2, cargo_metadata 0.23.1, cfb 0.14.0, darling 0.24.1, darling_core 0.24.1, darling_macro 0.24.1, derive_more 2.1.1, derive_more-impl 2.1.1, dom_query 0.30.0, http-body 1.1.0, http-body-util 0.1.5, hyper 1.13.1, hyper-util 0.1.22, ico 0.6.0, infer 0.22.0, libsqlite3-sys 0.35.0, minisign-verify 0.3.2, mio 1.2.6, new_debug_unreachable 1.0.6, phf 0.14.0, phf_generator 0.14.0, phf_macros 0.14.0, phf_shared 0.14.0, plist 1.10.5, precomputed-hash 0.1.1, quick-xml 0.42.0, rfd 0.18.0, rusqlite 0.37.0, schemars 0.8.22, schemars_derive 0.8.22, simd-adler32 0.3.10, slab 0.4.12, strict-num 0.1.1, strsim 0.11.1, synstructure 0.14.0, tokio 1.54.2, tokio-util 0.7.20, tower 0.5.3, tower-http 0.6.11, tower-layer 0.3.3, tower-service 0.3.3, tracing 0.1.45, tracing-attributes 0.1.32, tracing-core 0.1.37, try-lock 0.2.5, urlpattern 0.6.0, want 0.3.2, webview2-com 0.39.1, webview2-com-macros 0.8.1, webview2-com-sys 0.39.1, winnow 1.0.5, zip 9.10.0, zmij 1.0.23

**MIT OR Apache-2.0** (138): anyhow 1.0.105, arrayvec 0.7.9, base64 0.23.1, bitflags 2.13.2, block-buffer 0.12.3, camino 1.2.6, cargo-platform 0.3.3, cfg-if 1.0.5, cookie 0.18.4, cpufeatures 0.3.2, crc32fast 1.5.6, crossbeam-channel 0.5.17, crossbeam-utils 0.8.23, crypto-common 0.2.2, deranged 0.5.9, digest 0.11.3, dirs 7.0.0, dirs-sys 0.5.0, displaydoc 0.2.7, dtoa 1.0.11, dyn-clone 1.0.20, erased-serde 0.4.12, fdeflate 0.3.7, flate2 1.1.11, form_urlencoded 1.2.3, futures-channel 0.3.34, futures-core 0.3.34, futures-io 0.3.34, futures-macro 0.3.34, futures-sink 0.3.34, futures-task 0.3.34, futures-util 0.3.34, getrandom 0.2.17, getrandom 0.3.4, getrandom 0.4.4, glob 0.3.4, hashbrown 0.12.3, hashbrown 0.15.5, hashbrown 0.17.2, hashlink 0.10.0, heck 0.5.0, html5ever 0.40.1, http 1.6.0, httparse 1.10.1, hybrid-array 0.4.16, idna 1.1.0, image 0.25.10, ipnet 2.12.3, itoa 1.0.19, jsonptr 0.8.2, keyboard-types 0.7.0, keyboard-types 0.8.3, libc 0.2.191, lock_api 0.4.14, log 0.4.35, markup5ever 0.40.0, mime 0.3.18, num-conv 0.2.2, num-traits 0.2.19, once_cell 1.21.4, parking_lot 0.12.5, parking_lot_core 0.9.12, percent-encoding 2.3.2, png 0.17.16, png 0.18.1, powerfmt 0.2.1, proc-macro2 1.0.107, quote 1.0.47, regex 1.13.2, regex-automata 0.4.19, regex-syntax 0.8.12, reqwest 0.13.5, rustls-pki-types 1.16.0, rustls-platform-verifier 0.7.1, scopeguard 1.2.0, semver 1.0.28, serde 1.0.230, serde-untagged 0.1.9, serde_core 1.0.230, serde_derive 1.0.230, serde_derive_internals 0.29.1, serde_json 1.0.157, serde_repr 0.1.21, serde_spanned 1.1.3, serde_with 3.25.0, serde_with_macros 3.25.0, serialize-to-javascript 0.1.2, serialize-to-javascript-impl 0.1.2, servo_arc 0.5.0, sha2 0.11.3, siphasher 1.0.5, smallvec 1.16.6, socket2 0.6.7, stable_deref_trait 1.2.1, string_cache 0.11.0, syn 2.0.119, syn 3.0.10, tempfile 3.27.0, tendril 0.5.1, thiserror 2.0.21, thiserror-impl 2.0.21, time 0.3.55, time-core 0.1.9, time-macros 0.2.32, tokio-rustls 0.26.6, toml 1.2.3+spec-1.1.0, toml_datetime 1.1.3+spec-1.1.0, toml_parser 1.1.7+spec-1.1.0, toml_writer 1.2.0+spec-1.1.0, tray-icon 0.27.0, typed-path 0.13.0, typeid 1.0.3, typenum 1.20.1, unicode-segmentation 1.14.0, url 2.5.9, web-time 1.1.0, web_atoms 0.3.0, windows 0.62.2, windows-collections 0.3.2, windows-core 0.62.2, windows-future 0.3.2, windows-implement 0.60.2, windows-interface 0.59.3, windows-link 0.101.0, windows-link 0.2.1, windows-numerics 0.3.1, windows-registry 0.101.0, windows-result 0.101.0, windows-result 0.4.1, windows-strings 0.101.0, windows-strings 0.5.1, windows-sys 0.101.0, windows-sys 0.59.0, windows-sys 0.61.2, windows-targets 0.52.6, windows-threading 0.2.1, windows-version 0.1.7, windows_x86_64_msvc 0.52.6

**MIT OR Apache-2.0 OR Zlib** (1): raw-window-handle 0.6.2

**MIT OR Zlib OR Apache-2.0** (2): miniz_oxide 0.8.9, miniz_oxide 0.9.1

**MIT/Apache-2.0** (5): bitflags 1.3.2, fallible-iterator 0.3.0, fallible-streaming-iterator 0.1.9, ident_case 1.0.1, json-patch 5.0.0

**MPL-2.0** (5): cssparser 0.38.0, cssparser-macros 0.7.1, dtoa-short 0.3.5, option-ext 0.2.0, selectors 0.41.0

**Unicode-3.0** (18): icu_collections 2.4.0, icu_locale_core 2.4.0, icu_normalizer 2.4.0, icu_normalizer_data 2.4.0, icu_properties 2.4.0, icu_properties_data 2.4.0, icu_provider 2.4.0, litemap 0.8.3, potential_utf 0.1.6, tinystr 0.8.5, writeable 0.6.4, yoke 0.8.4, yoke-derive 0.8.4, zerofrom 0.1.8, zerofrom-derive 0.1.8, zerotrie 0.2.5, zerovec 0.11.9, zerovec-derive 0.11.7

**Unlicense OR MIT** (5): aho-corasick 1.1.5, byteorder 1.5.1, byteorder-lite 0.1.0, memchr 2.8.4, winapi-util 0.1.11

**Unlicense/MIT** (2): same-file 1.0.6, walkdir 2.5.1

**Zlib** (3): foldhash 0.1.5, foldhash 0.2.0, zlib-rs 0.6.10

**Zlib OR Apache-2.0 OR MIT** (1): bytemuck 1.25.2

## npm-pakketten (interface)

**Apache-2.0 OR MIT** (1): @tauri-apps/api 2.13.0

**MIT** (7): framer-motion 15.0.3, motion 15.0.3, motion-dom 15.0.3, motion-utils 15.0.0, react 19.3.1, react-dom 19.3.1, scheduler 0.28.0

**MIT OR Apache-2.0** (2): @tauri-apps/plugin-dialog 2.9.0, @tauri-apps/plugin-updater 2.14.1

**OFL-1.1** (2): @fontsource/barlow 5.3.1, @fontsource/barlow-semi-condensed 5.3.1
