# Compact Encoding for Blood

The `blood-port` branch adds a standalone `compact_encoding` library alongside the JavaScript v2.19.0 reference. The first native codec is `uint`.

```blood
let bytes = std.bytes.Bytes.with_capacity(compact_encoding.uint_size(4200))
compact_encoding.uint_encode(mut bytes, 4200)
let reader = std.bytes.Reader.new(bytes)
assert compact_encoding.uint_decode(mut reader) == .Some(4200)
assert reader.pos() == 3
```

Append values to the same buffer and decode them with the same reader. For a bounded frame, pass only its slice to the reader. A short read returns `.None`. A marker already read stays consumed, as in the JavaScript implementation. Copy the reader before decoding if you need to retry a partial frame.

The encoder uses the shortest width. The decoder also accepts wider representations. Blood preserves all 64 bits. For exact interoperability with JavaScript numbers, stay within `0..=9007199254740991`.

Run from a standalone checkout with the latest stable Blood release.

```sh
blood test
blood test --engine native
blood check
blood lint
```

The [Quince interoperability runner](https://github.com/lispmeister/quince/tree/blood-rewrite/interop/compact-encoding/runner) compares both directions against the upstream JavaScript revision.
