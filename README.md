# protobuf-m

> Protocol Buffers 35.1 (the C++ runtime), through C++23 modules.

**English** · [简体中文](README.zh.md) · [Upstream](https://github.com/protocolbuffers/protobuf) · [Releases](https://github.com/mcpplibs/protobuf-m/releases) · [mcpp](https://github.com/mcpp-community/mcpp) · [Index](https://github.com/mcpplibs/mcpp-index)

[![C++23](https://img.shields.io/badge/C%2B%2B-23-blue.svg)](https://en.cppreference.com/w/cpp/23)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![mcpp-community](https://img.shields.io/badge/mcpp--community-mwrap-blue)](https://github.com/mcpp-community)
[![CI](https://github.com/mcpplibs/protobuf-m/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mcpplibs/protobuf-m/actions/workflows/ci.yml)

The upstream C++ API is unchanged: `google::protobuf::Message`, `DescriptorPool`,
`util::MessageDifferencer`, `Timestamp` are the upstream entities. The library is
`compat.protobuf` 35.1 over `compat.abseil` 20250512.1, built from the releases.
With `codegen`, the `protogen` build rule generates one importable C++ module per schema by default.

## Modules

- `import mcpplibs.mwrap.protobuf;`: messages, descriptors, reflection, arenas, repeated fields, maps, text format, the well-known types; re-exports the modules below
- `import mcpplibs.mwrap.protobuf.io;`: coded and zero-copy streams, the tokenizer
- `import mcpplibs.mwrap.protobuf.util;`: JSON (`json::`), `MessageDifferencer`, `TimeUtil`, `FieldMaskUtil`, delimited messages
- `import mcpplibs.mwrap.protobuf.compiler;`: parsing `.proto` files at run time (`Importer`, `Parser`)
- `import mcpplibs.mwrap.protobuf.io.gzip;`: `GzipInputStream`, `GzipOutputStream` (feature `gzip`)

> More Modules API -> [Usage](docs/usage.md) · [every exported name](docs/api.md)

## Getting started

```sh
mcpp new people --template mcpplibs.mwrap.protobuf@35.1
cd people
mcpp run
```

The default template demonstrates runtime reflection without compiling a schema.

## Generate C++ from a schema

These examples use this branch and a companion index providing `protoc-gen-cppm`
on Linux or macOS. The published `mwrap-35.1` release still generates headers.

Create a separate project with `mcpp new contacts --vcs none` next to the `protobuf-m` checkout. Copy the
[address book schema](examples/codegen/proto/addressbook.proto) to
`proto/addressbook.proto`. Both modes use the same dependency in `mcpp.toml`.

```toml
[dependencies]
mcpplibs.mwrap.protobuf = { path = "../protobuf-m", features = ["codegen"] }
```

### Modules by default

```cpp
// build.mcpp
import mcpp;
import protogen;

int main() {
    return protogen::generate_all() ? 0 : 1;
}
```

```cpp
// src/main.cpp
import std;
import addressbook;
import mcpplibs.mwrap.protobuf;

int main() {
    tutorial::AddressBook book;
    book.add_people()->set_name("Ada");
    tutorial::AddressBook copy;
    if (!copy.ParseFromString(book.SerializeAsString())) return 1;
    std::println("{}", copy.people(0).name());
    return 0;
}
```

### Header mode

Disable module generation in `build.mcpp`. Include the generated header before any imports.

```cpp
// build.mcpp
import mcpp;
import protogen;

int main() {
    return protogen::generate_all({
        .modules = false
    }) ? 0 : 1;
}
```

```cpp
// src/main.cpp
#include "addressbook.pb.h"
import std;
import mcpplibs.mwrap.protobuf;

int main() {
    tutorial::AddressBook book;
    book.add_people()->set_name("Ada");
    tutorial::AddressBook copy;
    if (!copy.ParseFromString(book.SerializeAsString())) return 1;
    std::println("{}", copy.people(0).name());
    return 0;
}
```

Both examples print `Ada` with `mcpp run`. See the [usage guide](docs/usage.md) for module naming.

## Features

| Feature | Purpose |
|---|---|
| `codegen` | protoc, protoc-gen-cppm and the `protogen` rule (not on Windows: protoc is not built there) |
| `gzip` | `GzipInputStream` / `GzipOutputStream` over compat.zlib, `import mcpplibs.mwrap.protobuf.io.gzip;` |
| `upb` | protobuf's C runtime from the same release, as gRPC links it (one protobuf in a program with both) |

## Abseil and headers

protobuf's API takes and returns Abseil types (`absl::Status`, `absl::string_view`, which
is `std::string_view`); this package exports no `absl` name. To name them, import
`mcpplibs.mwrap.abseil` or include the Abseil header. With GCC every `#include` of a
translation unit comes before its first `import`. The version macros are constants in
`mcpplibs::mwrap::protobuf::macros`; `GOOGLE_PROTOBUF_VERIFY_VERSION` and the other
macros come from `<mwrap/protobuf/macros.hpp>`.

## Build and testing

CI on Linux (x86_64, aarch64; GCC 16 and LLVM 23), macOS and Windows builds the modules
and runs the tests in the dev and release profiles: wire bytes, text and JSON round trips,
the well-known types, MessageDifferencer and FieldMaskUtil, coded and delimited streams,
a `.proto` parsed at run time, every macro mapping, header mixing; the gzip feature; and
code generation through protogen (not on Windows). The Web row runs the tests as
wasm32 under node. The export audit derives the record again from the headers on the
Linux LLVM row. A separate job scaffolds both templates as an installed package and runs
them.

## License

[Apache-2.0](LICENSE) for the wrapper, by mcpp-community ([NOTICE](NOTICE)). Protocol
Buffers remains under the BSD 3-Clause License ([upstream/protobuf/LICENSE](upstream/protobuf/LICENSE),
[README](upstream/protobuf/README.md)), utf8_range under MIT
([upstream/utf8_range/LICENSE](upstream/utf8_range/LICENSE)), and Abseil, which it links,
under Apache-2.0 ([upstream/abseil-cpp/LICENSE](upstream/abseil-cpp/LICENSE)).
