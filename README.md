<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/govex-go/govex/master/docs/media/logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/govex-go/govex/master/docs/media/logo-light.png" />
    <img alt="GoVex" src="https://raw.githubusercontent.com/govex-go/govex/master/docs/media/logo-light.png" width="280" />
  </picture>
</p>

<p align="center">
  <strong>Build fullstack web apps in pure Go.</strong><br />
  Components, reactive state, typed styles, and one binary to ship — zero Node.js.
</p>

<p align="center">
  <a href="https://govex-website.onrender.com">Website</a> ·
  <a href="https://github.com/govex-go/govex/blob/master/docs/getting-started.md">Docs</a> ·
  <a href="https://youtu.be/IubNxdEoZz8">Intro Video</a> ·
  <a href="https://github.com/govex-go/govex/discussions">Discussions</a> ·
  <a href="https://github.com/govex-go/govex/discussions/374">Extensions Wishlist</a>
</p>

<p align="center">
  <a href="https://github.com/govex-go/govex/blob/master/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0057FF" /></a>
  <img alt="Go 1.22+" src="https://img.shields.io/badge/go-1.22%2B-00ADD8" />
  <a href="https://github.com/govex-go/govex/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/govex-go/govex?color=0057FF" /></a>
  <a href="https://github.com/govex-go/govex/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/govex-go/govex?style=social" /></a>
</p>

---

### What is GoVex?

**GoVex** is an open-source, fullstack web framework for Go. You write components in `.gox` files where markup, reactive state, and Go logic live together. **Vex**, its compiler, turns them into plain Go and compiles everything into a single self-contained binary with server-rendered HTML and real-time WebSocket updates.

### Ecosystem

| Repository | Description |
| --- | --- |
| [`govex-go/govex`](https://github.com/govex-go/govex) | Core framework, Vex compiler, CLI (`govex`), LSP, router, runtime, and typed `govex/styles` |
| [`govex-go/govex-icons`](https://github.com/govex-go/govex-icons) | Typed SVG icon pack ready to install with `govex add` |
| [`govex-go/registry`](https://github.com/govex-go/govex/discussions/371) | *Coming soon* — community short-name package registry (`govex add <name>`) |
| [`govex-go/extension-template`](https://github.com/govex-go/govex/discussions/374) | *Coming soon* — starter template repository for community extensions |

> Exploring UI kits? Check out community component libraries like **VexUI** and share yours in [Discussions](https://github.com/govex-go/govex/discussions)!

### Quick Start

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/govex-go/govex/master/scripts/install.sh | sh

# Windows (PowerShell)
irm https://raw.githubusercontent.com/govex-go/govex/master/scripts/install.ps1 | iex

# Or via Go (1.22+)
go install github.com/govex-go/govex/cmd/govex@latest
```

```bash
govex init my-app
govex dev my-app
```

### Build an Extension & Contribute

Scaffold a reusable GoVex package in seconds:

```bash
govex init my-govex-ext --template ext
cd my-govex-ext
govex check
govex dev examples/playground
```

- Read the [Creating Extensions guide](https://github.com/govex-go/govex/blob/master/docs/creating-extensions.md)
- Claim an idea from the [Community Extensions Wishlist (#374)](https://github.com/govex-go/govex/discussions/374)
- Help spread the word with tutorials, blog posts, demos, or videos in any language — share them in [Discussions](https://github.com/govex-go/govex/discussions)!

<p align="center">
  <em>Built together by the GoVex community. <a href="https://github.com/govex-go/govex">Star the repo</a> to support the project!</em>
</p>
