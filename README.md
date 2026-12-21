# example-rust

Rust 项目模板。

## 环境要求

- [Rust](https://www.rust-lang.org/tools/install)（edition 2024）

## 快速开始

```bash
cargo run
```

## 构建

```bash
cargo build --release
```

## 测试

```bash
cargo test
```

## 支持平台

| 平台 | 架构 | 目标 |
|------|------|------|
| Windows | x86_64 | `x86_64-pc-windows-msvc` |
| macOS | aarch64 | `aarch64-apple-darwin` |
| Linux | x86_64 | `x86_64-unknown-linux-gnu` |

## 发布流程

项目使用 [release-please](https://github.com/googleapis/release-please-action) 自动化版本管理：

1. 向 `main` 分支推送提交
2. release-please 自动生成/更新发布 PR
3. 合并发布 PR 后，各平台独立构建，将可执行文件、README 和更新日志打成 `.tar.gz` 包，直接上传到对应的 GitHub Release
