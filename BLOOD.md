# Compact Encoding for Blood

The `blood-port` branch adds a standalone `compact_encoding` library alongside the JavaScript v2.19.0 reference. The public namespace is `compact_encoding`. Each family lives in a separate module with a sibling test file.

```blood
let bytes = std.bytes.Bytes.with_capacity(compact_encoding.uint_size(4200))
compact_encoding.uint_encode(mut bytes, 4200)
let reader = std.bytes.Reader.new(bytes)
assert compact_encoding.uint_decode(mut reader) == .Some(4200)
assert reader.pos() == 3
```

Append values to the same buffer and decode them with the same reader. For a bounded frame, pass only its slice to the reader. A short read returns `.None`. A marker already read stays consumed, as in the JavaScript implementation. Copy the reader before decoding if you need to retry a partial frame.

## Shared codec contract

- Call `*_size` to precompute the byte count. Use `*_encode(mut out, ...)` to append to `std.bytes.Bytes`. A checked encoder returning `false` leaves the output unchanged.
- `*_decode(mut reader, ...)` returns `Option<T>`. Outer `.None` means truncated, invalid or unsupported input. No payload read crosses the reader's end. Already parsed headers can remain consumed on failure. Raw fields consume the rest of the supplied slice, including zero bytes at EOF.
- [The composition test](composition_tests.blood) shows a length-prefixed integer and string decoded with a bounded child reader. It checks full consumption before advancing the original reader. Incremental callers can keep the original position and try again with a larger input.
- Borrowed byte slices retain their source lifetime. Keep the underlying buffer alive and copy the slice if it must outlive the reader.

| Module             | Conventions                                                                                                                                                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `uint`, `integers` | `u64` and ZigZag `i64`. Variable encodings emit the shortest width and accept wider forms. `fixed_uint_*` and `fixed_int_*` accept widths 1–8 in bytes, encoded little-endian. Size is optional for fixed integers. Invalid widths or out-of-range values fail before writing. Use exact JS integers after ZigZag for cross-language tests. |
| `floats`           | `float32_*` and `float64_*` preserve IEEE 754 bits in little-endian order, even at unaligned positions. Their size functions take no arguments.                                                                                                                                                                                             |
| `big_numbers`      | `biguint64` and `bigint64` take fixed-width native integers. `biguint` and `bigint` use `std.bigint.BigInt`. Unsigned input must be nonnegative and encoded magnitudes must fit `std.bigint.MAX_LIMBS` 64-bit limbs. Validate these preconditions before calling.                                                                           |
| `buffers`          | `buffer_decode` returns `.Some(.None)` for a null or empty buffer. `arraybuffer_decode` preserves an empty slice and rejects a short payload even where JS would zero-fill. `raw` and `raw_uint8array` omit the length.                                                                                                                     |
| `strings`          | `string` prefixes the UTF-8 byte length. `raw_string` omits it. Complete fields with malformed UTF-8 use replacement characters.                                                                                                                                                                                                            |
| `fixed`            | `fixed_*` takes width in bytes, with `fixed32_*` and `fixed64_*` shortcuts. Sizing and encoding reject incorrect lengths.                                                                                                                                                                                                                   |
| `lexint`           | Input must be a nonnegative finite integer-valued `f64`. Invalid inputs return size zero and fail to encode. Large values can lose precision. Avoid 4294967296–4294967546 in streams. The v2.19.0 encoder emits bytes for these values that require more data to decode, which can consume a following field.                               |

## Tests and fixtures

For each family, translate upstream cases into `<family>_tests.blood`. Keep test-only adapters and JS fixtures in Quince under `interop/compact-encoding/`. Each `<family>/cases.mjs` exports a function of the pinned JavaScript module. Return cases with a codec name, codec object, native values and a lossless string formatter. Register the family in the shared driver and adapter. Verify each encoded length, exact bytes, final cursor and both decoding directions. Mark raw payloads explicitly and document exceptional reference behavior separately.

Run from a standalone checkout with the latest stable Blood release.

```sh
blood test
blood test --engine native
blood check
blood lint
```

The [Quince interoperability runner](https://github.com/lispmeister/quince/tree/blood-rewrite/interop/compact-encoding/runner) compares both directions against the upstream JavaScript revision.
