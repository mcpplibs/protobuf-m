# protobuf-m

> 以 C++23 模块使用 Protocol Buffers 35.1（C++ 运行时）。

[English](README.md) · **简体中文** · [Upstream](https://github.com/protocolbuffers/protobuf) · [Releases](https://github.com/mcpplibs/protobuf-m/releases) · [mcpp](https://github.com/mcpp-community/mcpp) · [Index](https://github.com/mcpplibs/mcpp-index)

[![C++23](https://img.shields.io/badge/C%2B%2B-23-blue.svg)](https://en.cppreference.com/w/cpp/23)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![mcpp-community](https://img.shields.io/badge/mcpp--community-mwrap-blue)](https://github.com/mcpp-community)
[![CI](https://github.com/mcpplibs/protobuf-m/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mcpplibs/protobuf-m/actions/workflows/ci.yml)

上游 C++ API 不变：`google::protobuf::Message`、`DescriptorPool`、`util::MessageDifferencer`、
`Timestamp` 就是上游实体。库由 `compat.protobuf` 35.1 提供，基于 `compat.abseil` 20250512.1，
两者均从发布包构建。启用 `codegen` 后，`protogen` 默认将每个 `.proto` 生成为可直接导入的 C++ 模块。

## Modules

- `import mcpplibs.mwrap.protobuf;`：消息、描述符、反射、arena、repeated 字段、map、文本格式、well-known types；并重导出下列模块
- `import mcpplibs.mwrap.protobuf.io;`：coded / zero-copy 流、tokenizer
- `import mcpplibs.mwrap.protobuf.util;`：JSON（`json::`）、`MessageDifferencer`、`TimeUtil`、`FieldMaskUtil`、带长度前缀的消息
- `import mcpplibs.mwrap.protobuf.compiler;`：运行时解析 `.proto`（`Importer`、`Parser`）
- `import mcpplibs.mwrap.protobuf.io.gzip;`：`GzipInputStream`、`GzipOutputStream`（feature `gzip`）

> More Modules API -> [用法](docs/usage.md) · [全部导出名](docs/api.md)

## 快速开始

```sh
mcpp new people --template mcpplibs.mwrap.protobuf@35.1
cd people
mcpp run
```

默认模板演示运行时反射，不需要编译协议文件。

## 从协议文件生成 C++ 代码

以下示例使用本分支的构建规则和提供 `protoc-gen-cppm` 的配套索引，适用于 Linux 和 macOS。
已发布的 `mwrap-35.1` 仍按原有规则生成头文件。

在 `protobuf-m` 同级目录用 `mcpp new contacts --vcs none` 创建独立项目。将[通讯录协议](examples/codegen/proto/addressbook.proto)
放到项目的 `proto/addressbook.proto`，在 `mcpp.toml` 中添加依赖。两种方式共用这份配置。

```toml
[dependencies]
mcpplibs.mwrap.protobuf = { path = "../protobuf-m", features = ["codegen"] }
```

### 默认使用模块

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

### 头文件方式

在 `build.mcpp` 中显式关闭模块生成。将生成的头文件放在所有 `import` 之前。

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

两种写法运行 `mcpp run` 都会输出 `Ada`。目录与模块名的对应关系见[使用指南](docs/usage.md)。

## Features

| Feature | 用途 |
|---|---|
| `codegen` | 构建机使用的 protoc、protoc-gen-cppm 和 `protogen` 规则（Windows 不可用：那里不构建 protoc） |
| `gzip` | 基于 compat.zlib 的 `GzipInputStream` / `GzipOutputStream`，`import mcpplibs.mwrap.protobuf.io.gzip;` |
| `upb` | 同一发布中的 protobuf C 运行时，供 gRPC 链接（两者同用时只有一份 protobuf） |

## Abseil 与头文件

protobuf 的 API 使用 Abseil 类型（`absl::Status`、`absl::string_view`，即
`std::string_view`）；本包不导出任何 `absl` 名字。需要书写这些名字时，import
`mcpplibs.mwrap.abseil` 或 include Abseil 头文件。GCC 要求翻译单元的所有 `#include` 位于
第一个 `import` 之前。
版本宏是 `mcpplibs::mwrap::protobuf::macros` 中的常量；`GOOGLE_PROTOBUF_VERIFY_VERSION`
等其余宏由 `<mwrap/protobuf/macros.hpp>` 提供。

## 构建与测试

CI 在 Linux（x86_64、aarch64；GCC 16 与 LLVM 23）、macOS、Windows 上构建模块，并在 dev 与
release 两种 profile 下运行测试：线上字节、文本与 JSON 往返、well-known types、
MessageDifferencer 与 FieldMaskUtil、coded 与带长度前缀的流、运行时解析 `.proto`、每个宏映射、
头文件混用；gzip feature；以及经 protogen 的代码生成（Windows 除外）。Web 行在 node 下以
wasm32 运行测试。导出审计在 Linux LLVM 行上从头文件重新推导记录。另一个作业把两个模板作为
已安装包生成并运行。

## 许可

封装层为 [Apache-2.0](LICENSE)，归属 mcpp-community（[NOTICE](NOTICE)）。Protocol Buffers 保持
BSD 3-Clause（[upstream/protobuf/LICENSE](upstream/protobuf/LICENSE)、[README](upstream/protobuf/README.md)），
utf8_range 为 MIT（[upstream/utf8_range/LICENSE](upstream/utf8_range/LICENSE)），其链接的 Abseil 为
Apache-2.0（[upstream/abseil-cpp/LICENSE](upstream/abseil-cpp/LICENSE)）。
