# protobuf-varint-deframer

Incremental push state machine for framing varint (LEB128)
length-prefixed streams, protobuf-compatible.

Framing such a stream means reading a varint length delimiter, then
that many payload bytes, from input that arrives in arbitrary
fragments. `Deframer` does exactly that: feed it bytes as they arrive;
a complete frame comes back as `Ok(Some(frame))`, and `Ok(None)` means
more data is needed.

## Usage

```rust
use protobuf_varint_deframer::Deframer;

let mut deframer = Deframer::builder().build();

// Feed any fragment of the byte stream.
let frame = deframer.feed(&[0x03, 0x61, 0x62, 0x63][..])?;
assert!(frame.is_some());
```

Limits are configuration, never a protocol rule: the payload cap
defaults to 4 MiB (`DEFAULT_MAX_PAYLOAD_LENGTH`), the varint delimiter
itself is bounded by `max_length_delimiter` (default `u64::MAX`, the
full protobuf range), and `UNLIMITED_MAX_PAYLOAD_LENGTH` (`usize::MAX`) disables
the cap when the caller is trusted.

## Add to your project

```sh
cargo add protobuf-varint-deframer
```

## License

Copyright (c) 2026-present [celet-ff-io](https://github.com/celet-ff-io)

`protobuf-varint-deframer` is made available under the terms of
either the MIT License or the Apache License 2.0, at your option.

See the LICENSE-APACHE and LICENSE-MIT files for license details.
