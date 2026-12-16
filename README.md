# RustDesk Server Program

[![build](https://github.com/rustdesk/rustdesk-server/actions/workflows/build.yaml/badge.svg)](https://github.com/rustdesk/rustdesk-server/actions/workflows/build.yaml)

[**Download**](https://github.com/rustdesk/rustdesk-server/releases)

[**Manual**](https://rustdesk.com/docs/en/self-host/)

[**FAQ**](https://github.com/rustdesk/rustdesk/wiki/FAQ)

[**How to migrate OSS to Pro**](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/#convert-from-open-source)

Self-host your own RustDesk server, it is free and open source.

## Security patch in this repository

This tree is based on upstream `1.1.16`; the `libs/hbb_common` submodule is vendored in, and it
carries a fix for the unauthenticated oversized-frame crash (upstream issue #712):

- `BytesCodec::decode_head` no longer calls `reserve()` with the length announced in the frame
  header. That length is unauthenticated input: a few junk bytes such as `stats\r\n` decode to a
  ~488 MiB length and an up-front reservation aborts the whole process on a small server. The
  buffer now grows only as payload bytes actually arrive.
- `hbbs` bounds control messages on its TCP listeners (main, NAT test, WebSocket is bounded by
  tungstenite) to `MAX_MESSAGE_KB` KiB, default `64`, capped at `65536`. Connections that
  announce a bigger frame are dropped on the header.
- `hbbr` bounds the relay request to 128 KiB until both legs are paired; a leg that stays framed
  after pairing is then opened up for session data. HTTP/WebSocket upgrade timeouts remain the
  upstream ones.

Build (static musl binaries):

```bash
cargo build --release --target x86_64-unknown-linux-musl --bin hbbs --bin hbbr
```

## How to build manually

```bash
cargo build --release
```

Three executables will be generated in target/release.

- hbbs - RustDesk ID/Rendezvous server
- hbbr - RustDesk relay server
- rustdesk-utils - RustDesk CLI utilities

You can find updated binaries on the [Releases](https://github.com/rustdesk/rustdesk-server/releases) page.

If you want extra features, [RustDesk Server Pro](https://rustdesk.com/pricing.html) might suit you better.

If you want to develop your own server, [rustdesk-server-demo](https://github.com/rustdesk/rustdesk-server-demo) might be a better and simpler start for you than this repo.

## Installation

Please follow this [doc](https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/)
