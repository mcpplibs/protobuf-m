---
name: mcpplibs-mwrap-protobuf
description: Use Protocol Buffers 35.1 from C++23 modules as import mcpplibs.mwrap.protobuf, with optional protoc code generation through the codegen feature and protogen rule.
---

# mcpplibs.mwrap.protobuf

`mcpplibs.mwrap.protobuf` wraps Protocol Buffers 35.1 (the C++ runtime `compat.protobuf` over
`compat.abseil 20250512.1`) as C++23 modules. Upstream names and namespaces stay unchanged; only
`#include` becomes `import`. Version `35.1.1` is a wrapper revision over upstream 35.1.

## Use it

```toml
[dependencies]
mcpplibs.mwrap.protobuf = "35.1.1"
```

```cpp
import std;
import mcpplibs.mwrap.protobuf;

int main() {
    google::protobuf::Timestamp ts;
    ts.set_seconds(1);
    std::println("{}", ts.seconds());
}
```

- Root module `mcpplibs.mwrap.protobuf` re-exports `mcpplibs.mwrap.protobuf.{io,util,compiler,macros}`.
- With `features = ["gzip"]`: `import mcpplibs.mwrap.protobuf.io.gzip;` for `GzipInputStream` /
  `GzipOutputStream` (adds `compat.zlib`).
- With `features = ["upb"]`: protobuf's C runtime, as gRPC links it.
- Abseil types (`absl::Status`, `absl::string_view` = `std::string_view`) are used through prototypes;
  import `mcpplibs.mwrap.abseil` to name them. No `absl` name is exported here.
- Version macros are constants in `mcpplibs::mwrap::protobuf.macros`; other macros come from
  `<mwrap/protobuf/macros.hpp>`, included before imports (GCC requires all includes before imports).

## Generate code from `.proto` files

```toml
[dependencies]
mcpplibs.mwrap.protobuf = { version = "35.1.1", features = ["codegen"] }
```

```cpp
// build.mcpp
import mcpp;
import protogen;
int main() { return protogen::generate_all() ? 0 : 1; }
```

With `proto/addressbook.proto`, `protogen` generates the module `addressbook.pb` (the `.pb` suffix
mirrors `addressbook.pb.h`); use `import addressbook.pb;`. A schema under `proto/shared/x.proto`
is `import shared.x.pb;`; `.module_prefix = "app"` yields `app.shared.x.pb`. The proto `package`
becomes the C++ namespace. Import every module whose types you name.

Header mode: `protogen::generate_all({.modules = false})` and `#include "addressbook.pb.h"` before
imports. Code generation uses the `protoc` and `protoc-gen-cppm` host tools from `compat.protobuf`
on Linux, macOS and Windows.

## Quirks

- Code generation is a host step for the build machine; target code still links the same
  `compat.protobuf 35.1` the host tool was built from, so generator/runtime ABI cannot skew.
- Nested types are reached through the parent type (`tutorial::Person::PhoneNumber`).
- Every exported name is an upstream entity; `docs/api.md` in the package lists them.
- Regenerate the wrapper with the repository's `tools/surface.py`; do not hand-edit `src/*.cppm`.
