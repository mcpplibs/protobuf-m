# Using mcpplibs.mwrap.protobuf

[README](../README.md) · [every exported name](api.md)

`import mcpplibs.mwrap.protobuf;` declares protobuf 35.1's C++ API as its headers do: the
names are the upstream entities, in the namespaces upstream declares them in
(`google::protobuf`, `::io`, `::util`, `::json`, `::compiler`). The library is
`compat.protobuf` 35.1 (libprotobuf and utf8_range) over `compat.abseil` 20250512.1.

## Modules

| Module | Holds |
|---|---|
| `mcpplibs.mwrap.protobuf` | `Message`, `MessageLite`, `Reflection`, `Descriptor` and the other descriptors, `DescriptorPool`, `DynamicMessageFactory`, `Arena`, `RepeatedField`, `RepeatedPtrField`, `Map`, `TextFormat`, `UnknownFieldSet`, the well-known types (`Any`, `Timestamp`, `Duration`, `Struct`, `Value`, `FieldMask`, `Empty`, the wrappers, `Api`, `Type` …) and `descriptor.proto`'s messages; re-exports the four below |
| `mcpplibs.mwrap.protobuf.io` | `CodedInputStream`, `CodedOutputStream`, the zero-copy streams, `Tokenizer`, `ErrorCollector`, `Printer` |
| `mcpplibs.mwrap.protobuf.util` | `json::MessageToJsonString` / `JsonStringToMessage` (also as `util::`), `MessageDifferencer`, `TimeUtil` with the Timestamp/Duration operators, `FieldMaskUtil`, `SerializeDelimitedTo*` / `ParseDelimitedFrom*`, `TypeResolver` |
| `mcpplibs.mwrap.protobuf.compiler` | `Importer`, `DiskSourceTree`, `SourceTree`, `Parser`, `MultiFileErrorCollector` |
| `mcpplibs.mwrap.protobuf.macros` | the version macros as constants, `GOOGLE_PROTOBUF_WIRE_FORMAT_MAKE_TAG` as a constexpr function |
| `mcpplibs.mwrap.protobuf.io.gzip` | `GzipInputStream`, `GzipOutputStream`: only with the `gzip` feature (compat.protobuf defines them only then); import it by name |

Names in implementation namespaces (`internal`) are not exported, except their operators,
which apply to public types and are found by argument-dependent lookup. The constants
`kint32max` … `kuint64max` (`static` in the headers) are declared again in
`mcpplibs::mwrap::protobuf`.

## Generate messages with protogen

The published `mwrap-35.1` release generates headers. The two modes below
require the rules in this checkout and a `compat.protobuf` index entry
providing both `protoc` and `protoc-gen-cppm` on Linux or macOS.
Use a sibling checkout for the examples in the [README](../README.md).

```toml
[dependencies]
mcpplibs.mwrap.protobuf = { path = "../protobuf-m", features = ["codegen"] }
```

### Modules by default

Put the [address book schema](../examples/codegen/proto/addressbook.proto)
in `proto/addressbook.proto`. Use this `build.mcpp` for the whole directory.

```cpp
import mcpp;
import protogen;

int main() {
    return protogen::generate_all() ? 0 : 1;
}
```

In `src/main.cpp`, import the generated module to name the messages.
Import the runtime module when you also use its API.

```cpp
import std;
import addressbook;
import mcpplibs.mwrap.protobuf;

int main() {
    tutorial::AddressBook book;
    book.add_people()->set_name("Ada");
    std::println("{}", book.people(0).name());
}
```

The path determines the module name. The schema's `package tutorial;`
determines the C++ namespace `tutorial`. For example, moving the same file
changes the import but preserves `tutorial::AddressBook`.

| Protocol file | Default import | With `.module_prefix = "app"` |
|---|---|---|
| `proto/addressbook.proto` | `import addressbook;` | `import app.addressbook;` |
| `proto/shared/address-book.proto` | `import shared.address_book;` | `import app.shared.address_book;` |

Use valid C++ identifiers. Hyphens become underscores, and duplicate module
names within a plan are rejected. Each schema generates a `.pb.cppm` interface
alongside the `.pb.h` and `.pb.cc` files. Import each module whose types you
name directly. Access nested types through their parent, e.g. `tutorial::Person::PhoneNumber`.

For example, set the prefix for every schema under `proto/` in `build.mcpp`:

```cpp
return protogen::generate_all({.module_prefix = "app"}) ? 0 : 1;
```

The generated module exposes top-level messages, enums and their values,
the enum helpers `_Name`, `_Parse` and `_IsValid`, and file-level extensions.
The [runtime API](api.md) lists the names provided by the library itself.

### Header mode

Keep the same `codegen` dependency and opt out of module generation in `build.mcpp`.

```cpp
import mcpp;
import protogen;

int main() {
    return protogen::generate_all({
        .modules = false
    }) ? 0 : 1;
}
```

Include the generated header before any imports. For `proto/addressbook.proto`
the consumer includes only the public header. This mode produces no `.pb.cppm`.

```cpp
#include "addressbook.pb.h"
import std;
import mcpplibs.mwrap.protobuf;

int main() {
    tutorial::AddressBook book;
    book.add_people()->set_name("Ada");
    std::println("{}", book.people(0).name());
}
```

Run `mcpp run` in either project to print `Ada`.

### Options

| Option | Effect |
|---|---|
| `.modules` | Generate named module interfaces by default. Set to `false` for headers. |
| `.module_prefix` | For `addressbook.proto`, `"app"` yields `app.addressbook`. |
| `.proto_dir` | the directory scanned (default `proto`) |
| `.extra_dirs` | further trees to generate from, each also an `-I` root |
| `.imports` | `-I` roots searched only (their code comes from elsewhere) |
| `.lite` | `--cpp_out=lite:`: `MessageLite` classes, no descriptors or reflection |
| `.descriptor_set` | also `<name>.pb.desc`, the FileDescriptorSet with imports |
| `.protoc_args` | any other protoc flag |
| `.plugins` | protoc plugins: `protogen::plugin{name, binary, params, suffixes}` |

`generate({"name"})` names files; `plan_all()` returns the edges for inspection or editing
before `submit()`. A gRPC project uses grpc-m's `grpcgen` instead, which adds the gRPC
plugin. On Windows compat.protobuf 35.1 does not build protoc, so `codegen` fails there with
a message; generate on Linux or macOS.

## Abseil

protobuf's API uses Abseil types: `absl::Status` and `absl::StatusOr` (JSON, TextFormat
errors), `absl::string_view` (= `std::string_view`), `absl::Cord`. No `absl` name is
exported here; a value of these types is used through its members without naming it
(`if (!json::MessageToJsonString(m, &s).ok())`). To name a type, import
`mcpplibs.mwrap.abseil` (the same entities, linked once) or include its header.

## Macros

`mcpplibs::mwrap::protobuf::macros` holds `GOOGLE_PROTOBUF_VERSION`,
`PROTOBUF_VERSION` (7035001) and their `_SUFFIX` strings, and
`GOOGLE_PROTOBUF_WIRE_FORMAT_MAKE_TAG(number, wire_type)`. The others —
`GOOGLE_PROTOBUF_VERIFY_VERSION` (a statement), the `GOOGLE_PROTOBUF_ARCH_*` switches,
annotations — come from `<mwrap/protobuf/macros.hpp>`, included before the imports.

## Platforms

Linux (x86_64, aarch64), macOS, Windows (x86_64) and the Web (wasm32-emscripten): the
runtime everywhere; `codegen` where protoc builds (not Windows).
