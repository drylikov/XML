# XML

<a href="https://github.com/drylikov/XML/actions/workflows/ci.yml"><img src="https://github.com/drylikov/XML/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="https://ziglang.org/download/0.16.0/release-notes.html"><img src="https://img.shields.io/badge/Zig-0.16.0-F7A41D?logo=zig&logoColor=white" alt="Zig 0.16.0"></a>

A streaming, non-allocating XML tokenizer written in Zig.

## Features

- Zero allocations — scans directly over an input slice (`[]const u8`).
- Pull-based streaming API via `xml.next()`.
- Tracks `line`, `column`, and `error_note` when encountering invalid tokens.
- Supports declarations (`<?xml ...?>`), opening/closing/self-closing tags, attributes, text content, and multi-line comments.

## Building

```bash
zig build
```

## Testing

```bash
zig build test
```

## Usage

```zig
const Xml = @import("xml");

var xml: Xml = .{ .bytes = "<?xml version=\"1.0\"?><root><item/></root>" };
while (true) {
    const token = xml.next();
    if (token.tag == .eof or token.tag == .invalid) break;
    // handle token.tag and token.bytes
}
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
