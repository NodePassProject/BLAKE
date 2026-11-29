# BLAKE

Pure-Swift BLAKE2b and BLAKE3 hash functions, used by [Anywhere](https://github.com/NodePassProject/Anywhere).
No dependencies beyond Foundation.

## BLAKE2b

```swift
import BLAKE

let digest = BLAKE2b.hash(data: message)
let short = BLAKE2b.hash(data: message, digestByteCount: 32)

var hasher = BLAKE2b(key: key, digestByteCount: 32)
hasher.update(data: part1)
hasher.update(data: part2)
let mac = hasher.finalize()
```

- Digest length: 1 to 64 bytes (`BLAKE2b.maximumDigestByteCount`), 64 by default.
- Keyed mode: a key of 1 to 64 bytes (`BLAKE2b.maximumKeyByteCount`).

## BLAKE3

```swift
import BLAKE

let digest = BLAKE3.hash(data: message)
let long = BLAKE3.hash(data: message, outputByteCount: 64)

let mac = BLAKE3(key: key32).finalize()

let subkey = BLAKE3.deriveKey(context: "example 2026-01-01 session key", keyMaterial: secret)
```

- Hash, keyed hash (32-byte key, `BLAKE3.keyByteCount`) and key derivation modes.
- Extendable output: `finalize(outputByteCount:)` returns any length, 32 bytes by default.

## Incremental hashing

Both hashers are value types. `update(data:)` accepts any `DataProtocol`, and
`update(bufferPointer:)` takes an `UnsafeRawBufferPointer`. `finalize()` does not consume the
hasher, so more data can be appended afterwards. `finalize(into:)` writes the output into a
caller-owned buffer.

## Requirements

iOS 18, macOS 15, tvOS 18 or watchOS 11; Swift tools 6.4.
