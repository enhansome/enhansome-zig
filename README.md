# Awesome Zig with stars

[<img src="https://ziglang.org/zig-logo-light.svg" align="right" width="100">](https://ziglang.org)

[Zig](https://en.wikipedia.org/wiki/Zig_\(programming_language\)) is a general-purpose programming language and toolchain for maintaining robust, optimal and reusable software.

> \[!IMPORTANT]
> Zig is a rapidly evolving language. Some projects listed here may require a specific version of the Zig compiler (e.g., the latest `master` or a stable release like `0.13.0`). Always check the project's repository for compatibility.

[Contributing](contributing.md)

## Contents

<!-- toc -->

* [Fundamentals](#fundamentals)
  * [Learning Resources](#learning-resources)
  * [Community](#community)
  * [Text Editors](#text-editors)
  * [Linters](#linters)
  * [Documentation and Testing](#documentation-and-testing)
  * [Package and Version Manager](#package-and-version-manager)
  * [Utility](#utility)
  * [Linker](#linker)
  * [Performance Benchmark](#performance-benchmark)
* [Language Essentials](#language-essentials)
  * [Memory Allocator and Management](#memory-allocator-and-management)
  * [Data Structure and Algorithm](#data-structure-and-algorithm)
  * [String Processing](#string-processing)
  * [Parser Library](#parser-library)
  * [Logging Processing](#logging-processing)
  * [File Format Processing](#file-format-processing)
  * [Date, Time and Timezones](#date-time-and-timezones)
  * [Command Line and Argument Parser](#command-line-and-argument-parser)
  * [Finite State Machine](#finite-state-machine)
* [Systems Programming](#systems-programming)
  * [Asynchronous Runtime](#asynchronous-runtime)
  * [Multithreading](#multithreading)
  * [Embedded Development](#embedded-development)
  * [Operating Systems](#operating-systems)
  * [Compilers and Interpreters](#compilers-and-interpreters)
  * [Emulators](#emulators)
  * [Kernel and Containers](#kernel-and-containers)
* [Network & Web](#network--web)
  * [Network](#network)
  * [Browser](#browser)
  * [Web Framework](#web-framework)
  * [Web3 Framework](#web3-framework)
  * [WebAssembly](#webassembly)
* [Data & Science](#data--science)
  * [Database](#database)
  * [Linear Algebra](#linear-algebra)
  * [Scientific Computation](#scientific-computation)
  * [Machine Learning Framework](#machine-learning-framework)
  * [Large Language Model](#large-language-model)
  * [Machine Learning](#machine-learning)
  * [Encryption](#encryption)
  * [Sensor and Communication Interface](#sensor-and-communication-interface)
* [Multimedia & Graphics](#multimedia--graphics)
  * [GPU Computing](#gpu-computing)
  * [Graphics Library](#graphics-library)
  * [GUI](#gui)
  * [Game Development](#game-development)
  * [Audio Processing](#audio-processing)
  * [Image and Video Processing](#image-and-video-processing)
* [Interoperability](#interoperability)
  * [FFI Bindings](#ffi-bindings)
  * [Build with Zig](#build-with-zig)

<!-- tocstop -->

## Fundamentals

### Learning Resources

* [Zig Language Reference](https://ziglang.org/documentation/master/) - An introduction to the language with examples.
* [Zig In-depth Overview](https://ziglang.org/learn/overview/) - In-depth Overview of the Zig philosophy.
* [Zig Guide](https://zig.guide) - Get started with the Zig programming language.
* [Zig cookbook](https://cookbook.ziglang.cc/) - A collection of simple Zig programs that demonstrate good practices to accomplish common programming tasks.
* [Zig in 30 minutes](https://gist.github.com/ityonemo/769532c2017ed9143f3571e5ac104e50) - A half-hour to learn Zig.
* [Ziglings](https://ziglings.org/) - Learn the Zig programming language by fixing tiny broken programs.
* [Learning Zig](https://www.openmymind.net/learning_zig/) - This guide aims to make you comfortable with Zig. It assumes prior programming experience, though not in any particular language.
* [Zig 圣经](https://course.ziglang.cc/) - Chinese 简单、快速地学习 Zig.
* [Изучаем язык программирования Zig](https://zig-lang.ru/) - Russian textbook and blog about Zig.
* [Introduction to Zig - a project based book](https://pedropark99.github.io/zig-book/) - This is an open book by author `Pedro Duarte Faria` that provides an introduction to the Zig programming language, which is a new general-purpose, and low-level language for building robust and optimal software.
* [Systems Programming with Zig](https://www.manning.com/books/systems-programming-with-zig) - This book teaches how to write quality, useful Zig applications without relying on libraries or frameworks.
* [Zen of Zig](https://zenofzig.com) - Interactive Zig book, teaching from beginner to intermediate level with playgrounds and illustrations. Also available on [Leanpub](https://leanpub.com/zenofzig).

### Community

* [Zigistry/Zigistry](https://github.com/Zigistry/Zigistry) ⭐ 713 | 🐛 8 | 🌐 Svelte | 📅 2026-10-03 - A place where you can find all the libraries that suit your Zig lang needs.
* [Ziggit](https://ziggit.dev/) - The Zig forum.
* [Discord](https://discord.gg/zig) - Official Zig Discord server.
* [ZigCC](https://ziglang.cc) - Chinese Zig community.
* [Reddit](https://www.reddit.com/r/Zig/) - The Zig subreddit.
* [Zig Monthly](https://zig.news/) - Articles and news from the community.

### Text Editors

* [zigtools/zls](https://github.com/zigtools/zls) ⭐ 5,406 | 🐛 168 | 🌐 Zig | 📅 2026-11-23 - The @ziglang language server for all your Zig editor tooling needs, from autocomplete to goto-def! [installation](https://zigtools.org/zls/install/).
* [neurocyte/flow](https://github.com/neurocyte/flow) ⭐ 2,571 | 🐛 67 | 🌐 Zig | 📅 2026-11-30 - Flow Control - a programmer's text editor written in Zig.
* [zed-extensions/Zig](https://github.com/zed-extensions/zig) ⭐ 98 | 🐛 17 | 🌐 Rust | 📅 2026-06-07 - Zig extension for Zed editor.
* [jinzhongjia/zig-lamp](https://github.com/jinzhongjia/zig-lamp) ⚠️ Archived - Improve the Zig development experience in Neovim.
* [jinzhongjia/znvim](https://github.com/jinzhongjia/znvim) ⭐ 30 | 🐛 1 | 🌐 Zig | 📅 2026-02-06 - Neovim remote rpc client implementation with Zig.
* [jinzhongjia/zig-analyzer](https://github.com/jinzhongjia/zig-analyzer) ⭐ 20 | 🐛 0 | 🌐 Zig | 📅 2026-11-30 - A language server (LSP) for Zig, built on an incremental query engine. AI-generated.
* [Tetralux/sublime-zig](https://github.com/Tetralux/sublime-zig) ⭐ 3 | 🐛 0 | 📅 2025-09-23 - My own, more lightweight, syntax highlighting for the Zig Programming Language.
* [FalsePattern/ZigBrains](https://codeberg.org/FalsePattern/ZigBrains) - JetBrains IDEs (CLion, IntelliJ IDEA and others) plugin for Zig.
* [ziglang/sublime-zig-language](https://codeberg.org/ziglang/sublime-zig-language) - Zig language support for Sublime Text.
* [ziglang/vscode-zig](https://codeberg.org/ziglang/vscode-zig) - Zig language support for VSCode.
* [ziglang/zig.vim](https://codeberg.org/ziglang/zig.vim) - Vim configuration for Zig.
* [ziglang/zig-mode](https://codeberg.org/ziglang/zig-mode) - Zig mode for Emacs.

### Linters

* [DonIsaac/zlint](https://github.com/DonIsaac/zlint) ⭐ 324 | 🐛 35 | 🌐 Zig | 📅 2026-11-26 - Linter for the Zig programming language.
* [KurtWagner/zlinter](https://github.com/KurtWagner/zlinter) ⭐ 117 | 🐛 6 | 🌐 Zig | 📅 2026-11-23 - Zig linter that is integrated from source into your `build.zig`.
* [forketyfork/zwanzig](https://github.com/forketyfork/zwanzig) ⭐ 33 | 🐛 4 | 🌐 Zig | 📅 2026-11-30 - Static analyzer for Zig with CFG-based checks (leaks, double-free, optional unwrap, stack escapes).
* [mstdokumaci/zsort](https://github.com/mstdokumaci/zsort) ⭐ 28 | 🐛 1 | 🌐 Zig | 📅 2026-10-21 - Import sorter/organizer with pre-commit hook support.

### Documentation and Testing

* [sb2bg/marionette](https://github.com/sb2bg/marionette) ⭐ 106 | 🐛 2 | 🌐 Zig | 📅 2026-11-16 - Deterministic simulation testing for Zig with a `std.Io` implementation, letting you inject faults and replay failures from seeds.
* [kristoff-it/zig-doctest](https://github.com/kristoff-it/zig-doctest) ⭐ 79 | 🐛 1 | 🌐 Zig | 📅 2024-05-27 - A tool for testing snippets of code, useful for websites and books that talk about Zig.
* [newmathphys/kern](https://github.com/newmathphys/kern) ⭐ 15 | 🐛 15 | 🌐 Python | 📅 2026-11-30 - Zero-trust verification gateway: a claim is admitted only with machine evidence, so every Z3 proof DAG is re-checked inside KERN's own Zig kernel and each counterexample is replayed against the real function in Python (for C/Zig/Rust the counterexample comes from the SMT model with machine-type bounds). Contract annotations (`@kern:requires`/`@kern:ensures`) are checked in Python, Zig, C and Rust, and the toolchain ships 125 Lean 4 theorems with 0 `sorry`. AI-assisted.
* [ryo-zen/zig-docs-mcp](https://github.com/ryo-zen/zig-docs-mcp) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2026-06-04 - MCP server providing access to Zig language docs, stdlib references, and working code examples.

### Package and Version Manager

* [justrach/nanobrew](https://github.com/justrach/nanobrew) ⭐ 1,165 | 🐛 18 | 🌐 Zig | 📅 2026-11-30 - A fast macOS package manager written in Zig.
* [marler8997/zigup](https://github.com/marler8997/zigup) ⭐ 1,128 | 🐛 54 | 🌐 Zig | 📅 2025-06-14 - Download and manage Zig compilers.
* [tristanisham/zvm](https://github.com/tristanisham/zvm) ⭐ 1,102 | 🐛 2 | 🌐 Go | 📅 2026-11-30 - Lets you easily install/upgrade between different versions of Zig. ZLS install can be included. (written in Go).
* [nektro/zigmod](https://github.com/nektro/zigmod) ⭐ 954 | 🐛 19 | 🌐 Zig | 📅 2026-10-25 - A package manager for the Zig programming language.
* [mitchellh/zig-overlay](https://github.com/mitchellh/zig-overlay) ⭐ 562 | 🐛 10 | 🌐 Nix | 📅 2026-11-30 - Nix flake for the Zig compiler.
* [mlugg/setup-zig](https://github.com/mlugg/setup-zig) ⭐ 241 | 🐛 2 | 🌐 JavaScript | 📅 2026-01-19 - Install a Zig compiler for usage in GitHub Actions workflows.
* [Cloudef/zig2nix](https://github.com/Cloudef/zig2nix) ⭐ 199 | 🐛 8 | 🌐 Nix | 📅 2026-11-30 - Flake for packaging, building and running Zig projects.
* [indaco/malt](https://github.com/indaco/malt) ⭐ 188 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Homebrew's whole ecosystem, none of its weight: a single Zig binary with native post\_install and a themeable TUI and CLI.
* [nix-community/zon2nix](https://github.com/nix-community/zon2nix) ⭐ 128 | 🐛 14 | 🌐 Zig | 📅 2026-09-14 - Convert dependencies in build.zig.zon files to Nix expressions.
* [vezel-dev/zig-sdk](https://github.com/vezel-dev/zig-sdk) ⭐ 111 | 🐛 14 | 🌐 C# | 📅 2026-11-23 - An MSBuild SDK for building Zig, C, and C++ projects using the Zig compiler.
* [zigtools/zpm](https://github.com/zigtools/zpm) ⭐ 104 | 🐛 0 | 🌐 Nix | 📅 2024-05-29 - Zig package manager helper.
* [asdf-community/asdf-zig](https://github.com/asdf-community/asdf-zig) ⭐ 83 | 🐛 1 | 🌐 Python | 📅 2026-10-31 - Zig plugin for the [asdf](https://github.com/asdf-vm/asdf) ⭐ 25,636 | 🐛 156 | 🌐 Go | 📅 2026-11-30 version manager.
* [hendriknielaender/zvm](https://github.com/hendriknielaender/zvm) ⭐ 77 | 🐛 2 | 🌐 Zig | 📅 2026-10-29 - A fast and simple Zig version manager written in Zig.
* [weezy20/zv](https://github.com/weezy20/zv) ⭐ 54 | 🐛 0 | 🌐 Rust | 📅 2026-06-11 - Fast Zig/ZLS version manager + project starter kit written in Rust. Binaries available for macOS/Windows/Linux.
* [Cloudef/nix-zig-stdenv](https://github.com/Cloudef/nix-zig-stdenv) ⚠️ Archived - Zig based cross-compiling toolchain.
* [lispking/zvm](https://github.com/lispking/zvm) ⭐ 34 | 🐛 5 | 🌐 Zig | 📅 2026-04-30 - A fast, dependency-free version manager for Zig written in Zig.
* [jsomedon/night.zig](https://github.com/jsomedon/night.zig) ⭐ 33 | 🐛 1 | 🌐 Shell | 📅 2023-05-31 - Simple tool that just install & update Zig nightly.
* [Getzig](https://github.com/matklad/hello-getzig) ⭐ 9 | 🐛 0 | 🌐 Shell | 📅 2023-06-02 - An idea for a Zig version manager along the lines of gradle wrapper.
* [joachimschmidt557/zigpkgs](https://github.com/joachimschmidt557/zigpkgs) ⚠️ Archived - A collection of Zig packages built with Nix.
* [rosarp/nu-zigup](https://github.com/rosarp/nu-zigup) ⭐ 1 | 🐛 0 | 🌐 Nushell | 📅 2025-10-18 - Download & manage Zig compilers & zls binaries. Script is written in nushell.

### Utility

* [ghostty](https://github.com/ghostty-org/ghostty) ⭐ 64,646 | 🐛 262 | 🌐 Zig | 📅 2026-11-30 - Modern terminal emulator written in Zig.
* [NilsIrl/dockerc](https://github.com/NilsIrl/dockerc) ⭐ 4,905 | 🐛 25 | 🌐 Zig | 📅 2025-01-02 - Container image to single executable compiler.
* [zmx](https://github.com/neurosnap/zmx) ⭐ 2,312 | 🐛 20 | 🌐 Zig | 📅 2026-11-27 - Session persistence for terminal processes.
* [Arnau478/hevi](https://github.com/Arnau478/hevi) ⚠️ Archived - A minimalistic and modernized hex viewer, written in Zig.
* [midasdf/zt](https://github.com/midasdf/zt) ⭐ 90 | 🐛 0 | 🌐 Zig | 📅 2026-10-07 - Ultra-fast, minimal terminal emulator written in Zig with fbdev, X11, Wayland, and macOS backends.
* [BrookJeynes/jido](https://github.com/BrookJeynes/jido) ⭐ 83 | 🐛 2 | 🌐 Zig | 📅 2026-09-12 - Jido (formerly known as zte) is a small terminal file explorer, written in Zig.
* [zlist](https://github.com/here-Leslie-Lau/zlist) ⭐ 64 | 🐛 4 | 🌐 Zig | 📅 2026-11-27 - A simple, colorful alternative to ls built with Zig.
* [forketyfork/architect](https://github.com/forketyfork/architect) ⭐ 52 | 🐛 8 | 🌐 Zig | 📅 2026-11-30 - A flexible terminal grid for multi-agent AI workflows.
* [aikoschurmann/zog](https://github.com/aikoschurmann/zog) ⭐ 52 | 🐛 0 | 🌐 Zig | 📅 2026-11-26 - Fast JSONL search engine with a SQL-like query language for filtering, field extraction and aggregation. A SIMD prefilter skips lines that cannot match and a validating parser decides the rest exactly. AI-assisted.
* [rockorager/zzdoc](https://github.com/rockorager/zzdoc) ⭐ 37 | 🐛 0 | 🌐 Zig | 📅 2026-10-12 - A scdoc-compatible manpage compiler for use in build.zig.
* [xcaeser/zig-dotenv](https://github.com/xcaeser/zig-dotenv) ⭐ 31 | 🐛 0 | 🌐 Zig | 📅 2026-11-07 - A powerful Zig library for loading, parsing, and managing environment variables from .env files.
* [Decryptu/zigdex](https://github.com/Decryptu/zigdex) ⭐ 26 | 🐛 0 | 🌐 Zig | 📅 2026-10-25 - Display Pokémon sprites in your terminal. A Zig rewrite of pokeget.
* [ensky0/tildaz](https://github.com/ensky0/tildaz) ⭐ 25 | 🐛 12 | 🌐 Zig | 📅 2026-11-12 - Native Quake-style drop-down terminal for Linux, macOS, and Windows, written in Zig on libghostty-vt. AI-assisted.
* [mtxr/claude-switch](https://github.com/mtxr/claude-switch) ⭐ 19 | 🐛 2 | 🌐 Zig | 📅 2026-11-23 - Switch between Claude Code and Claude Desktop accounts without logging out, with per-directory profiles and concurrent terminals. Standalone binaries for macOS and Linux; Claude Desktop support is macOS only. AI-assisted.
* [gaskam/workspace](https://github.com/gaskam/workspace) ⭐ 18 | 🐛 9 | 🌐 Zig | 📅 2025-07-05 - A powerful Zig-based tool to manage all your GitHub repositories with ease.
* [gauravnumber/move.zig](https://github.com/gauravnumber/move.zig) ⭐ 6 | 🐛 1 | 🌐 Zig | 📅 2025-05-28 - Zig-based mv with auto conflict resolution.
* [hspak/geteltorito-zig](https://github.com/hspak/geteltorito-zig) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2026-08-23 - Re-write of geteltorito in Zig.
* [ktarasov/check\_links](https://github.com/ktarasov/check_links) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2026-10-09 - A command-line utility (CLI) written in Zig for checking links on a web page. AI-assisted.
* [zdu](https://github.com/mjgil-zig/zdu) ⭐ 4 | 🐛 0 | 🌐 Zig | 📅 2026-06-08 - A fast, low-memory TUI disk usage analyzer written in Zig.
* [ktarasov/zigrep](https://github.com/ktarasov/zigrep) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2026-03-10 - A training project on the implementation of the similarity of the grep utility in Linux in the Zig language.
* [ghext](https://github.com/charlesrocket/ghext) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2026-07-06 - A small library for extracting head commits from Git repositories.
* [bare-devcontainer/templates](https://github.com/bare-devcontainer/templates/tree/main/src/zig) ⭐ 3 | 🐛 1 | 🌐 Shell | 📅 2026-11-30 - Security-focused Zig dev container with zls integration and a persistent build cache. The base image is available at [bare-devcontainer/images](https://github.com/bare-devcontainer/images/tree/main/zig) ⭐ 3 | 🐛 4 | 🌐 Shell | 📅 2026-11-30.
* [deatil/zig-dotenv](https://github.com/deatil/zig-dotenv) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-10-21 - A parse and set env library for Zig.
* [copyleftdev/whatthediff](https://github.com/copyleftdev/whatthediff) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-07-19 - Deterministic semantic diff across many files at once — finds consensus, drift, and outliers with inspectable evidence, from configs and JSON/YAML/XML/PDF to executables (SSDeep-style fuzzy analysis). Zero dependencies.
* [lkraider/keywise](https://github.com/lkraider/keywise) ⭐ 1 | 🐛 1 | 🌐 Zig | 📅 2026-09-07 - View saved logins from a local Firefox profile. Single binary, TUI and native GUI on macOS and Windows, five OS/arch targets. AI-assisted.
* [deatil/zig-rsa](https://github.com/deatil/zig-rsa) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-10-21 - An RSA library for Zig. No-AI.
* [fearedbliss/Honeydew](https://codeberg.org/fearedbliss/Honeydew) - A simple snapshot cleaner for OpenZFS written in Zig.
* [fearedbliss/Cantaloupe](https://codeberg.org/fearedbliss/Cantaloupe) - A simple backup replication tool for OpenZFS written in Zig.
* [rockorager.dev/lsr](https://tangled.sh/@rockorager.dev/lsr) - Efficient and fast `ls` alternative, written in Zig.
* [shepherdjerred/macos-cross-compiler](https://github.com/shepherdjerred/macos-cross-compiler) - Cross-compilation toolchain for Zig users to compile binaries for macOS on Linux.
* [nrdmn/ilo\_license\_key](https://github.com/nrdmn/ilo_license_key) - This library validates HP iLO license keys.
* [xsawyerx/vind](https://codeberg.org/xsawyerx/vind) - A tiny embeddable full-text search engine that also has a CLI app and a built-in service.
* [Illusionna/LocalTransfer](https://github.com/Illusionna/LocalTransfer) - A fast cross-platform HTTP file server.
* [hgrsd/duplik](https://codeberg.org/hgrsd/duplik) - Zig-based CLI to detect duplicate files. No-AI.

### Linker

* [kubkon/bold](https://github.com/kubkon/bold) ⚠️ Archived - A drop-in replacement for Apple’s system linker `ld`.

### Performance Benchmark

* [andrewrk/poop](https://github.com/andrewrk/poop) ⭐ 2,057 | 🐛 30 | 🌐 Zig | 📅 2026-05-04 - CLI Performance Observer written in Zig.
* [ziglang/gotta-go-fast](https://github.com/ziglang/gotta-go-fast) ⚠️ Archived - Performance Tracking for Zig.
* [hendriknielaender/zBench](https://github.com/hendriknielaender/zBench) ⭐ 233 | 🐛 8 | 🌐 Zig | 📅 2026-10-29 - Simple benchmarking library.
* [zackradisic/rust-vs-zig](https://github.com/zackradisic/rust-vs-zig) ⭐ 211 | 🐛 2 | 🌐 Rust | 📅 2023-06-21 - This is an experiment to evaluate Rust vs. Zig by writing a bytecode interpreter with GC in both languages and comparing them.
* [jnordwick/zmida](https://github.com/jnordwick/zmida) ⭐ 13 | 🐛 0 | 🌐 Zig | 📅 2026-10-11 - Benchmarking harness for CPU-bound code with adaptive trials, TSC timing, perf counters and text, CSV or gnuplot output. AI-assisted.
* [CoalNova/BasicCompare](https://github.com/CoalNova/BasicCompare) ⭐ 10 | 🐛 0 | 🌐 Zig | 📅 2023-05-23 - A basic comparative analysis of C, C++, Rust, and Zig.
* [lucascompython/zigXrustXc](https://github.com/lucascompython/zigXrustXc) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2025-05-08 - Performance of Zig vs Rust vs C.

## Language Essentials

### Memory Allocator and Management

* [DutchGhost/zorrow](https://github.com/DutchGhost/zorrow) ⭐ 119 | 🐛 0 | 🌐 Zig | 📅 2023-02-04 - Borrowchecker in Zig. This is a userlevel implementation of borrowchk in Zig.
* [Aandreba/zigrc](https://github.com/Aandreba/zigrc) ⭐ 95 | 🐛 0 | 🌐 Zig | 📅 2026-04-24 - Zig reference-counted pointers inspired by Rust's Rc and Arc. [aandreba.github.io/zigrc/](https://aandreba.github.io/zigrc/).
* [fengb/zee\_alloc](https://github.com/fengb/zee_alloc) ⚠️ Archived - Tiny Zig allocator primarily targeting WebAssembly.
* [suirad/adma](https://github.com/suirad/adma) ⭐ 66 | 🐛 0 | 🌐 Zig | 📅 2021-01-27 - A general purpose, multithreaded capable slab allocator for Zig.
* [dweiller/zimalloc](https://github.com/dweiller/zimalloc) ⭐ 46 | 🐛 7 | 🌐 Zig | 📅 2025-10-07 - A general purpose allocator for Zig, inspired by [mimalloc](https://github.com/microsoft/mimalloc) ⭐ 13,597 | 🐛 169 | 🌐 C | 📅 2026-11-30.
* [Hejsil/zig-gc](https://github.com/Hejsil/zig-gc) ⚠️ Archived - A super simple mark-and-sweep garbage collector written in Zig.
* [rdunnington/zig-stable-array](https://github.com/rdunnington/zig-stable-array) ⭐ 31 | 🐛 1 | 🌐 Zig | 📅 2026-05-22 - Address-stable array with a max size that allocates directly from virtual memory.
* [mdsteele/ziegfried](https://github.com/mdsteele/ziegfried) ⭐ 28 | 🐛 0 | 🌐 Zig | 📅 2021-07-21 - A general-purpose memory allocator for Zig.
* [dweiller/zig-composable-allocators](https://github.com/dweiller/zig-composable-allocators) ⭐ 21 | 🐛 0 | 🌐 Zig | 📅 2025-12-07 - Comptime-generic composable allocators.
* [hmusgrave/zcirc](https://github.com/hmusgrave/zcirc) ⭐ 16 | 🐛 0 | 🌐 Zig | 📅 2022-02-13 - A dynamic circular buffer allocator for Zig.
* [bcrist/Zig-TempAllocator](https://github.com/bcrist/Zig-TempAllocator) ⭐ 9 | 🐛 0 | 🌐 Zig | 📅 2026-10-26 - Arena allocator for interactive programs and simulations.
* [suirad/Seal](https://github.com/suirad/Seal) ⭐ 8 | 🐛 0 | 📅 2018-11-26 - An allocator that wraps another allocator and detects if memory is leaked after usage.
* [nsmryan/zig\_sealed\_and\_compact](https://github.com/nsmryan/zig_sealed_and_compact) ⭐ 7 | 🐛 2 | 🌐 Zig | 📅 2024-11-04 - Zig functions for memory management.
* [rvcas/mpool](https://github.com/rvcas/mpool) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2021-08-30 - A memory pool library written in Zig.
* [DutchGhost/maybeuninit](https://github.com/DutchGhost/maybeuninit) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2020-09-30 - MaybeUninit in Zig.

### Data Structure and Algorithm

* [TheAlgorithms/Zig](https://github.com/TheAlgorithms/Zig) ⭐ 423 | 🐛 0 | 🌐 Zig | 📅 2026-11-06 - Collection of Algorithms implemented in Zig.
* [yamafaktory/hypergraphz](https://github.com/yamafaktory/hypergraphz) ⭐ 132 | 🐛 0 | 🌐 Zig | 📅 2026-05-17 - HypergraphZ - A Hypergraph Implementation in Zig.
* [mitchellh/zig-graph](https://github.com/mitchellh/zig-graph) ⭐ 123 | 🐛 1 | 🌐 Zig | 📅 2022-09-13 - Directed graph data structure for Zig.
* [deckarep/ziglang-set](https://github.com/deckarep/ziglang-set) ⭐ 109 | 🐛 4 | 🌐 Zig | 📅 2026-10-02 - A generic and general purpose Set implementation for the Zig language.
* [williamw520/toposort](https://github.com/williamw520/toposort) ⭐ 98 | 🐛 0 | 🌐 Zig | 📅 2025-12-13 - Topological sort library that produces topological ordered nodes and dependence-free subsets.
* [hello-algo-zig](https://github.com/codingonion/hello-algo-zig) ⭐ 83 | 🐛 0 | 🌐 Zig | 📅 2023-07-16 - Zig programming language codes for the famous public project [《Hello, Algorithm》|《 Hello，算法 》](https://github.com/krahets/hello-algo) ⭐ 132,865 | 🐛 15 | 🌐 Python | 📅 2026-11-27 about data structures and algorithms.
* [kristoff-it/zig-cuckoofilter](https://github.com/kristoff-it/zig-cuckoofilter) ⭐ 83 | 🐛 0 | 🌐 Zig | 📅 2023-01-10 - Production-ready Cuckoo Filters for any C ABI compatible target.
* [Srekel/zig-sparse-set](https://github.com/Srekel/zig-sparse-set) ⭐ 82 | 🐛 1 | 🌐 Zig | 📅 2024-06-15 - Sparse sets for Zig, supporting both SOA and AOS style.
* [alichraghi/zort](https://github.com/alichraghi/zort) ⭐ 81 | 🐛 1 | 🌐 Zig | 📅 2026-08-13 - Zort: Sorting algorithms in Zig.
* [BraedonWooding/Lazy-Zig](https://github.com/BraedonWooding/Lazy-Zig) ⭐ 48 | 🐛 2 | 🌐 Zig | 📅 2023-12-08 - Linq in Zig.
* [CogitatorTech/ordered](https://github.com/CogitatorTech/ordered) ⭐ 42 | 🐛 2 | 🌐 Zig | 📅 2026-11-09 - A sorted collection library (sorted sets and sorted maps) for Zig.
* [OrlovEvgeny/lo.zig](https://github.com/OrlovEvgeny/lo.zig) ⭐ 38 | 🐛 1 | 🌐 Zig | 📅 2026-07-10 - A Lodash-style utility library for Zig with zero hidden allocations and lazy iterator-first design.
* [ramsyana/Zig-Math-Algorithms](https://github.com/ramsyana/Zig-Math-Algorithms) ⭐ 21 | 🐛 0 | 🌐 Zig | 📅 2025-08-05 - A collection of math algorithms in Zig—primes, Fibonacci, GCD, Euler's Totient, & more! Perfect for learning Zig & math.
* [Sahnvour/zig-containers](https://github.com/Sahnvour/zig-containers) ⭐ 18 | 🐛 0 | 🌐 Zig | 📅 2021-05-12 - A set of containers for Zig.
* [DutchGhost/ArrayVec](https://github.com/DutchGhost/ArrayVec) ⭐ 17 | 🐛 0 | 🌐 Zig | 📅 2020-07-14 - A library with an ArrayList-like API, except its a static array.
* [emekoi/deque.zig](https://github.com/emekoi/deque.zig) ⚠️ Archived - A lock free chase-lev deque for Zig.
* [booniepepper/zig-data-structures](https://github.com/booniepepper/zig-data-structures) ⭐ 17 | 🐛 1 | 🌐 Zig | 📅 2023-07-29 - Home to some experiments in Zig data structures.
* [jakubgiesler/VecZig](https://github.com/jakubgiesler/VecZig) ⚠️ Archived - Vector implementation in Zig.
* [BarabasGitHub/LZig4](https://github.com/BarabasGitHub/LZig4) ⭐ 10 | 🐛 0 | 🌐 Zig | 📅 2025-09-23 - Implementing lz4 in Zig.
* [marijnfs/zigtimsort](https://github.com/marijnfs/zigtimsort) ⭐ 8 | 🐛 0 | 🌐 Zig | 📅 2020-06-24 - TimSort implementation for Zig.
* [JacobCrabill/btree.zig](https://github.com/JacobCrabill/btree.zig) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2023-05-23 - Behavior Tree library written in Zig.
* [guanchzhou/zig-hilbert](https://github.com/guanchzhou/zig-hilbert) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Fast Hilbert curves, sortable marker keys, and S2 cell ids for Zig 0.17. AI-assisted.
* [guanchzhou/zig-planar](https://github.com/guanchzhou/zig-planar) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Planarity testing with embeddings, Kuratowski certificates, and 4- and 5-coloring of planar graphs. AI-assisted.
* [ok-ryoko/multiring.zig](https://github.com/ok-ryoko/multiring.zig) - Singly linked, cyclic and hierarchical abstract data type in Zig.
* [kobolds-io/stdx](https://gitlab.com/kobolds-io/stdx) - Helpful extensions to the Zig standard library.

### String Processing

* [JakubSzark/zig-string](https://github.com/JakubSzark/zig-string) ⭐ 588 | 🐛 2 | 🌐 Zig | 📅 2026-06-24 - Zig String (A UTF-8 String Library). This library is a UTF-8 compatible string library for the Zig programming language.
* [jecolon/zigstr](https://github.com/jecolon/zigstr) ⭐ 114 | 🐛 0 | 📅 2023-10-01 - Zigstr is a UTF-8 string type for Zig programs.
* [ziglibs/string-searching](https://github.com/ziglibs/string-searching) ⭐ 27 | 🐛 1 | 🌐 Zig | 📅 2026-06-28 - String(not limited to \[]const u8)-searching algorithms in Zig.
* [hwu1001/zig-string](https://github.com/hwu1001/zig-string) ⭐ 21 | 🐛 6 | 🌐 Zig | 📅 2021-02-01 - A String struct made for Zig.
* [shaik-abdul-thouhid/ezi-code](https://github.com/shaik-abdul-thouhid/ezi-code) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2026-10-03 - A comprehensive Unicode library for Zig covering UTF-8/16/32 encoding, normalization (NFC/NFD/NFKC/NFKD), segmentation (grapheme/word/sentence/line), casing, BiDi, collation (UCA/DUCET), and character properties. No dependencies.
* [atman/zg](https://codeberg.org/atman/zg) - Provides Unicode text processing for Zig projects. It works correctly with the Russian language and other languages.

### Parser Library

* [tree-sitter/zig-tree-sitter](https://github.com/tree-sitter/zig-tree-sitter) ⭐ 127 | 🐛 1 | 🌐 Zig | 📅 2026-06-27 - Zig bindings to the [Tree-sitter](https://tree-sitter.github.io/zig-tree-sitter/) parsing library.
* [OrlovEvgeny/zigquery](https://github.com/OrlovEvgeny/zigquery) ⭐ 13 | 🐛 0 | 🌐 Zig | 📅 2026-08-31 - Zig HTML parser and CSS selector engine for DOM querying and manipulation.
* [eoan-ermine/zig-strparse](https://github.com/eoan-ermine/zig-strparse) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-07-18 - Generic string parsing library for Zig.

### Logging Processing

* [chrischtel/nexlog](https://github.com/chrischtel/nexlog) ⭐ 112 | 🐛 0 | 🌐 Zig | 📅 2026-01-15 - A modern, feature-rich logging library for Zig with thread-safety, file rotation, and colorized output.
* [muhammad-fiaz/logly.zig](https://github.com/muhammad-fiaz/logly.zig) ⭐ 73 | 🐛 7 | 🌐 Zig | 📅 2026-10-31 - A modern, production-grade, high-performance structured logging library for Zig, built for speed and scalability.
* [emekoi/log.zig](https://github.com/emekoi/log.zig) ⭐ 28 | 🐛 2 | 🌐 Zig | 📅 2020-05-07 - A thread-safe logging library for Zig.
* [ross-weir/logex](https://github.com/ross-weir/logex) ⭐ 15 | 🐛 6 | 🌐 Zig | 📅 2026-06-08 - A library that enriches `std.log` logging with additional functionality and features.
* [sam701/slog](https://github.com/sam701/slog) ⭐ 12 | 🐛 5 | 🌐 Zig | 📅 2025-09-07 - A configurable, structured logging package for Zig with support for hierarchical loggers.
* [g41797/syslog](https://github.com/g41797/syslog) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2025-12-25 - A [syslog](https://en.wikipedia.org/wiki/Syslog) RFC5424 client library.

### File Format Processing

* [Arwalk/zig-protobuf](https://github.com/Arwalk/zig-protobuf) ⭐ 454 | 🐛 14 | 🌐 Zig | 📅 2026-11-29 - A protobuf 3 implementation for Zig.
* [ziglibs/known-folders](https://github.com/ziglibs/known-folders) ⭐ 328 | 🐛 3 | 🌐 Zig | 📅 2026-11-23 - Provides access to well-known folders across several operating systems.
* [kubkon/zig-yaml](https://github.com/kubkon/zig-yaml) ⚠️ Archived - YAML parser for Zig.
* [tiehuis/zig-regex](https://github.com/tiehuis/zig-regex) ⭐ 251 | 🐛 11 | 🌐 Zig | 📅 2026-01-18 - A regex implementation for the Zig programming language.
* [jecolon/ziglyph](https://github.com/jecolon/ziglyph) ⭐ 215 | 🐛 0 | 📅 2023-10-01 - Unicode text processing for the Zig programming language.
* [karlseguin/log.zig](https://github.com/karlseguin/log.zig) ⭐ 208 | 🐛 0 | 🌐 Zig | 📅 2026-11-11 - A structured logger for Zig.
* [ezequielramis/zimdjson](https://github.com/ezequielramis/zimdjson) ⭐ 177 | 🐛 9 | 🌐 Zig | 📅 2026-04-18 - Parsing gigabytes of JSON per second. Zig port of simdjson with fundamental features.
* [ziglibs/s2s](https://github.com/ziglibs/s2s) ⭐ 168 | 🐛 4 | 🌐 Zig | 📅 2026-10-30 - A Zig binary serialization format.
* [kivikakk/koino](https://github.com/kivikakk/koino) ⭐ 160 | 🐛 6 | 🌐 Zig | 📅 2026-02-26 - CommonMark + GFM compatible Markdown parser and renderer.
* [sam701/zig-toml](https://github.com/sam701/zig-toml) ⭐ 140 | 🐛 5 | 🌐 Zig | 📅 2026-11-19 - Zig TOML (v1.0.0) parser.
* [JacobCrabill/zigdown](https://github.com/JacobCrabill/zigdown) ⭐ 140 | 🐛 5 | 🌐 Zig | 📅 2026-11-16 - A Markdown toolset, not CommonMark-compliant by design, that renders to the terminal, HTML and Neovim, formats files and runs in-terminal slide shows. AI-assisted.
* [aeronavery/zig-toml](https://github.com/aeronavery/zig-toml) ⭐ 116 | 🐛 5 | 🌐 Zig | 📅 2024-08-18 - A TOML parser written in Zig.
* [OrlovEvgeny/serde.zig](https://github.com/OrlovEvgeny/serde.zig) ⭐ 94 | 🐛 5 | 🌐 Zig | 📅 2026-10-18 - Comptime serialization framework for Zig supporting JSON, MessagePack, TOML, YAML, ZON, and CSV.
* [mitchellh/zig-libxml2](https://github.com/mitchellh/zig-libxml2) ⭐ 87 | 🐛 1 | 🌐 Zig | 📅 2023-08-02 - Libxml2 built using Zig build system.
* [travisstaloch/protobuf-zig](https://github.com/travisstaloch/protobuf-zig) ⚠️ Archived - A protocol buffers implementation in Zig.
* [mattyhall/tomlz](https://github.com/mattyhall/tomlz) ⭐ 48 | 🐛 5 | 🌐 Zig | 📅 2024-09-28 - A well-tested TOML parsing library for Zig.
* [peymanmortazavi/csv-zero](https://github.com/peymanmortazavi/csv-zero) ⭐ 48 | 🐛 7 | 🌐 Zig | 📅 2026-11-24 - Zero allocation, SIMD-accelerated CSV iterator and emitter for Zig.
* [kivikakk/libpcre.zig](https://github.com/kivikakk/libpcre.zig) ⭐ 37 | 🐛 1 | 🌐 Zig | 📅 2026-02-04 - Zig bindings to libpcre.
* [xcaeser/glob.zig](https://github.com/xcaeser/glob.zig) ⭐ 19 | 🐛 0 | 🌐 Zig | 📅 2026-10-22 - Fast and reliable glob pattern matching in pure Zig.
* [nektro/zig-json](https://github.com/nektro/zig-json) ⭐ 18 | 🐛 0 | 🌐 Zig | 📅 2026-10-21 - A JSON library for inspecting arbitrary values.
* [nDimensional/zig-flatbuffers](https://github.com/nDimensional/zig-flatbuffers) ⭐ 15 | 🐛 2 | 🌐 Zig | 📅 2026-10-27 - FlatBuffers codegen for Zig, in Zig.
* [vi/zigmkv](https://github.com/vi/zigmkv) ⭐ 13 | 🐛 0 | 🌐 Zig | 📅 2025-09-27 - A (WIP) Matroska/webm (mkv) parser in Zig.
* [thejoshwolfe/hexdump-zip](https://github.com/thejoshwolfe/hexdump-zip) ⭐ 11 | 🐛 0 | 🌐 Zig | 📅 2025-03-30 - Produce an annotated hexdump of a zipfile.
* [goto-bus-stop/ziguid](https://github.com/goto-bus-stop/ziguid) ⭐ 7 | 🐛 0 | 🌐 Zig | 📅 2023-06-25 - GUID parsing/stringifying with Zig.
* [zoptia/zoptia0regex](https://github.com/zoptia/zoptia0regex) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2026-11-19 - A regular-expression (regex) library — a faithful, linear-time port of Go's regexp (RE2), proven byte-for-byte identical to Go via \~30k differential tests.
* [shaik-abdul-thouhid/ezi-gex](https://github.com/shaik-abdul-thouhid/ezi-gex) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2026-10-03 - Unicode-aware regex engine for Zig with runtime and comptime compilation, full \p{} Unicode property support, named captures, and custom pluggable backends (engines).
* [MahBestBro/regex](https://github.com/MahBestBro/regex) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2023-04-12 - A single file regex library written in and for Zig.
* [winksaville/zig-parse-number](https://github.com/winksaville/zig-parse-number) ⭐ 2 | 🐛 1 | 🌐 Zig | 📅 2019-03-05 - Implement ParseNumber which can parse any TypeId.Int or TypeId.Float.
* [npmonster/yayl](https://github.com/npmonster/yayl) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-10-06 - YAML 1.2 parser, editor and emitter for Zig. Byte-faithful round trips keep untouched bytes, comments and layout intact. AI-assisted.
* [h0rv/jsonschema.zig](https://github.com/h0rv/jsonschema.zig) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-11-03 - JSON Schema Draft 2020-12 validation and schema generation from Zig types. AI-assisted.
* [pedronaugusto/strand](https://github.com/pedronaugusto/strand) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-30 - Typed JSON Lines for Zig: one JSON value per line, read and written for append-only logs, line protocols and event streams. AI-assisted.
* [guanchzhou/zig-pkl](https://github.com/guanchzhou/zig-pkl) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-30 - Bindings for Apple Pkl over the Message Passing API, with typed evaluation, custom and external readers, and a Pkl-to-Zig code generator. AI-assisted.
* [demizer/markzig](https://github.com/demizer/markzig) - Pure Zig Markdown Parser.
* [javiorfo/prettizy](https://github.com/javiorfo/prettizy) - Zig library to prettify JSON and XML strings.
* [javiorfo/zig-epub](https://github.com/javiorfo/zig-epub) - Minimal Zig library for creating EPUB files.
* [rawC1nnamon/elfy.zig](https://github.com/rawC1nnamon/elfy.zig) - Tiny and fast ELF parsing library for Zig.
* [kobolds-io/gnoll](https://gitlab.com/kobolds-io/gnoll) - Zig application configuration handled well.
* [mattnite/protobuf](https://github.com/mattnite/protobuf) - A pure-Zig Protocol Buffers library with a standalone .proto parser, build-time code generator, and transport-agnostic RPC stub generation. Supports proto2 and proto3.
* [MASS4/MEGA4/KTX2](https://gitlab.com/mass4org/mega4/ktx2) - Engine-independent KTX2 texture reader for Zig, decoding compressed and Basis Universal textures to GPU-ready images.
* [MASS4/MEGA4/GUID](https://gitlab.com/mass4org/mega4/guid) - Standalone GUID/UUID library supporting `RFC 4122` v4 and `RFC 9562` v6 (time-ordered) with optional `serde` integration.

### Date, Time and Timezones

* [karlseguin/zul](https://github.com/karlseguin/zul) ⭐ 309 | 🐛 1 | 🌐 Zig | 📅 2026-10-31 - Some date/time handling functionality among the other functionality.
* [rockorager/zeit](https://github.com/rockorager/zeit) ⭐ 246 | 🐛 6 | 🌐 Zig | 📅 2026-11-07 - Generic date/time library, including time zone loading and conversion.
* [frmdstryr/zig-datetime](https://github.com/frmdstryr/zig-datetime) ⭐ 117 | 🐛 4 | 🌐 Zig | 📅 2026-03-09 - A datetime module for Zig with an API similar to Python's Arrow.
* [nektro/zig-time](https://github.com/nektro/zig-time) ⭐ 81 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - A date and time parsing and formatting library for Zig.
* [clickingbuttons/datetime](https://github.com/clickingbuttons/datetime) ⭐ 17 | 🐛 2 | 🌐 Zig | 📅 2025-05-09 - Generic Date, Time, and DateTime library.
* [deatil/zig-time](https://github.com/deatil/zig-time) ⭐ 12 | 🐛 0 | 🌐 Zig | 📅 2026-10-18 - A date and time parse and format library for Zig.
* [leroycep/zig-tzif](https://github.com/leroycep/zig-tzif) ⭐ 9 | 🐛 0 | 🌐 Zig | 📅 2024-07-26 - [TZif](https://datatracker.ietf.org/doc/html/rfc8536) parser that also handles POSIX timezone strings.
* [scento/zig-date](https://github.com/scento/zig-date) ⭐ 7 | 🐛 0 | 🌐 Zig | 📅 2023-03-26 - Time and date for Zig. Zig-date is a date and time library for the Zig, inspired by the popular Rust library [chrono](https://github.com/chronotope/chrono) ⭐ 4,017 | 🐛 191 | 🌐 Rust | 📅 2026-09-07.
* [leroycep/chrono-zig](https://github.com/leroycep/chrono-zig) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2024-04-24 - Zig port of the Rust chrono crate.
* [travisstaloch/date-zig](https://github.com/travisstaloch/date-zig) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2023-12-17 - Fast calendar algorithms ported to Zig (Cassio Neri's [EAF](https://github.com/cassioneri/eaf) ⭐ 64 | 🐛 0 | 🌐 C++ | 📅 2026-10-31).
* [FObersteiner/zdt](https://github.com/FObersteiner/zdt) - Timezoned Datetime in Zig. For learning purposes.

### Command Line and Argument Parser

* [Hejsil/zig-clap](https://github.com/Hejsil/zig-clap) ⭐ 1,644 | 🐛 7 | 🌐 Zig | 📅 2026-11-26 - A simple and easy to use command line argument parser library for Zig.
* [sam701/zig-cli](https://github.com/sam701/zig-cli) ⭐ 362 | 🐛 8 | 🌐 Zig | 📅 2026-10-22 - A simple package for building command line apps in Zig.
* [xcaeser/zli](https://github.com/xcaeser/zli) ⭐ 345 | 🐛 0 | 🌐 Zig | 📅 2026-11-16 - Zig command-line interfaces made easy. A blazing fast CLI framework. Build ergonomic, high-performance command-line tools with Zig.
* [MasterQ32/zig-args](https://github.com/MasterQ32/zig-args) ⭐ 312 | 🐛 10 | 🌐 Zig | 📅 2026-10-02 - Simple-to-use argument parser with struct-based config.
* [PrajwalCH/yazap](https://github.com/PrajwalCH/yazap) ⭐ 208 | 🐛 8 | 🌐 Zig | 📅 2026-11-24 - The ultimate Zig library for seamless command line parsing. Effortlessly handles options, subcommands, and custom arguments with ease. [prajwalch.github.io/yazap](https://prajwalch.github.io/yazap).
* [00JCIV00/cova](https://github.com/00JCIV00/cova) ⭐ 152 | 🐛 10 | 🌐 Zig | 📅 2026-10-05 - Commands, Options, Values, Arguments. A simple yet robust cross-platform command line argument parsing library for Zig.
* [jiacai2050/zigcli](https://github.com/jiacai2050/zigcli) ⭐ 134 | 🐛 5 | 🌐 Zig | 📅 2026-10-09 - A toolkit for building command lines programs in Zig.
* [CogitatorTech/chilli](https://github.com/CogitatorTech/chilli) ⭐ 63 | 🐛 2 | 🌐 Zig | 📅 2026-10-03 - Chilli 🌶️ is a minimalistic CLI framework for Zig.
* [judofyr/parg](https://github.com/judofyr/parg) ⭐ 52 | 🐛 0 | 🌐 Zig | 📅 2026-01-11 - Lightweight argument parser for Zig.
* [BanchouBoo/accord](https://github.com/BanchouBoo/accord) ⭐ 42 | 🐛 0 | 🌐 Zig | 📅 2025-08-07 - A simple argument parser for Zig.
* [kioz-wang/zargs](https://github.com/kioz-wang/zargs) ⭐ 31 | 🐛 7 | 🌐 Zig | 📅 2026-05-05 - Another Comptime-argparse for Zig.
* [GabrieleInvernizzi/zig-prompter](https://github.com/GabrieleInvernizzi/zig-prompter) ⭐ 27 | 🐛 0 | 🌐 Zig | 📅 2025-07-11 - A flexible library for building interactive command line prompts.
* [muhammad-fiaz/args.zig](https://github.com/muhammad-fiaz/args.zig) ⭐ 27 | 🐛 0 | 🌐 Zig | 📅 2026-10-31 - Fast, powerful, and developer-friendly CLI argument parsing library for Zig.
* [plutowang/zlap](https://github.com/plutowang/zlap) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2026-11-01 - A declarative, fluent, and type-safe command-line argument parser for Zig with subcommand support, inspired by Rust's clap.
* [sirkon/dap](https://github.com/sirkon/dap) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2026-11-26 - Declarative command-line argument parser for Zig with compile-time validation, subcommands, help, shell completions, extensive i18n support and command composition. AI-assisted.
* [hgrsd/zopt](https://codeberg.org/hgrsd/zopt) - Low-ceremony schemaless command line argument parser for the Zig ecosystem. No-AI.

### Finite State Machine

* [cryptocode/zigfsm](https://github.com/cryptocode/zigfsm) ⭐ 201 | 🐛 0 | 🌐 Zig | 📅 2026-04-17 - Zigfsm is a [finite state machine](https://en.wikipedia.org/wiki/Finite-state_machine) library for Zig.

## Systems Programming

### Asynchronous Runtime

* [mitchellh/libxev](https://github.com/mitchellh/libxev) ⭐ 3,617 | 🐛 83 | 🌐 Zig | 📅 2026-10-20 - A cross-platform, high-performance event loop that provides abstractions for non-blocking IO, timers, events, and more and works on Linux (io\_uring or epoll), macOS (kqueue), and WebAssembly + WASI. Available as both a Zig and C API.
* [kprotty/zap](https://github.com/kprotty/zap) ⭐ 552 | 🐛 1 | 🌐 Zig | 📅 2025-01-02 - An asynchronous runtime with a focus on performance and resource efficiency.
* [lithdew/pike](https://github.com/lithdew/pike) ⭐ 142 | 🐛 13 | 🌐 Zig | 📅 2023-03-25 - Async I/O for Zig.
* [Thomvanoorschot/backstage](https://github.com/Thomvanoorschot/backstage) ⭐ 47 | 🐛 3 | 🌐 Zig | 📅 2025-08-08 - Concurrent Actor framework.
* [neurocyte/thespian](https://github.com/neurocyte/thespian) ⭐ 35 | 🐛 0 | 🌐 C++ | 📅 2026-11-25 - An actor library for Zig, C & C++ applications.
* [floscodes/coroutinez](https://github.com/floscodes/coroutinez) ⭐ 8 | 🐛 0 | 🌐 Zig | 📅 2026-05-28 - A small runtime for running tasks using coroutines in Zig.

### Multithreading

* [g41797/mailbox](https://github.com/g41797/mailbox) ⭐ 122 | 🐛 0 | 🌐 Zig | 📅 2026-06-06 - A convenient inter-thread communication mechanism.

### Embedded Development

* [ZigEmbeddedGroup/microzig](https://github.com/ZigEmbeddedGroup/microzig) ⭐ 2,351 | 🐛 92 | 🌐 Zig | 📅 2026-11-29 - Unified abstraction layer and HAL for several microcontrollers.
* [markfirmware/zig-bare-metal-raspberry-pi](https://github.com/markfirmware/zig-bare-metal-raspberry-pi) ⭐ 107 | 🐛 6 | 🌐 Zig | 📅 2020-01-19 - Bare metal raspberry pi program written in Zig.
* [lupyuen/pinephone-nuttx](https://github.com/lupyuen/pinephone-nuttx) ⭐ 104 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Apache NuttX RTOS for PinePhone. Apache NuttX is a lightweight Real-Time Operating System (RTOS) that runs on PINE64 PinePhone. [lupyuen.github.io/articles/what](https://lupyuen.github.io/articles/what).
* [ZigEmbeddedGroup/raspberrypi-rp2040](https://github.com/ZigEmbeddedGroup/raspberrypi-rp2040) ⚠️ Archived - MicroZig Hardware Support Package for Raspberry Pi RP2040.
* [ZigEmbeddedGroup/regz](https://github.com/ZigEmbeddedGroup/regz) ⚠️ Archived - Generate Zig code from ATDF or SVD files for microcontrollers.
* [tralamazza/embedded\_zig](https://github.com/tralamazza/embedded_zig) ⭐ 83 | 🐛 3 | 🌐 Zig | 📅 2020-10-29 - A minimal Zig embedded ARM example (STM32F103 blue pill).
* [lupyuen/zig-bl602-nuttx](https://github.com/lupyuen/zig-bl602-nuttx) ⭐ 40 | 🐛 0 | 🌐 Zig | 📅 2022-10-18 - Zig on RISC-V BL602 with Apache NuttX RTOS and LoRaWAN.
* [markfirmware/zig-bare-metal-microbit](https://github.com/markfirmware/zig-bare-metal-microbit) ⭐ 38 | 🐛 4 | 🌐 Zig | 📅 2021-10-24 - Bare metal microbit program written in Zig.
* [nmeum/zig-riscv-embedded](https://github.com/nmeum/zig-riscv-embedded) ⭐ 34 | 🐛 0 | 🌐 Zig | 📅 2023-11-23 - Experimental Zig-based CoAP node for the HiFive1 RISC-V board.
* [justinbalexander/svd2zig](https://github.com/justinbalexander/svd2zig) ⭐ 32 | 🐛 5 | 🌐 Zig | 📅 2021-04-04 - Convert System View Description (svd) files to Zig headers for baremetal development.
* [Elara6331/zig-gpio](https://github.com/Elara6331/zig-gpio) ⭐ 25 | 🐛 1 | 🌐 Zig | 📅 2024-08-19 - A Zig library for controlling GPIO lines on Linux systems.
* [mqttiotstuff/iotmonitor](https://github.com/mqttiotstuff/iotmonitor) ⭐ 24 | 🐛 2 | 🌐 Zig | 📅 2026-10-10 - PainLess, Monitor and State server for iot mqtt devices, and software agents. This daemon permit to maintain the execution of constellations of mqtt devices and associated agents.
* [eastonman/zesty-core](https://github.com/eastonman/zesty-core) ⭐ 23 | 🐛 0 | 🌐 Zig | 📅 2021-12-21 - A RISC-V OS written in Zig.
* [leecannon/zig-sbi](https://github.com/leecannon/zig-sbi) ⭐ 21 | 🐛 0 | 🌐 Zig | 📅 2026-06-23 - Zig wrapper around the RISC-V SBI specification.
* [ringtailsoftware/zeptolibc](https://github.com/ringtailsoftware/zeptolibc) ⭐ 19 | 🐛 0 | 🌐 Zig | 📅 2025-10-23 - Essential libc functions in Zig for freestanding targets.
* [ZigEmbeddedGroup/stmicro-stm32](https://github.com/ZigEmbeddedGroup/stmicro-stm32) ⚠️ Archived - HAL for stm32 (STMicro) devices.
* [yvt/zig-armv8m-test](https://github.com/yvt/zig-armv8m-test) ⚠️ Archived - Example Zig-based app for Armv8-M + TrustZone.
* [hspak/brightnessztl](https://github.com/hspak/brightnessztl) ⭐ 10 | 🐛 1 | 🌐 Zig | 📅 2026-08-23 - A CLI to control device backlight.

### Operating Systems

* [ZystemOS/Pluto](https://github.com/ZystemOS/pluto) ⭐ 740 | 🐛 34 | 🌐 Zig | 📅 2024-01-03 - An x86 kernel written in Zig.
* [AndreaOrru/zen](https://github.com/AndreaOrru/zen) ⭐ 538 | 🐛 1 | 🌐 Zig | 📅 2025-09-21 - Experimental operating system written in Zig.
* [marlersoft/zigwin32](https://github.com/marlersoft/zigwin32) ⭐ 462 | 🐛 31 | 🌐 Zig | 📅 2026-11-19 - A complete autogenerated set of Zig bindings for the Win32 API.
* [jzck/kernel-zig](https://github.com/jzck/kernel-zig) ⭐ 434 | 🐛 2 | 🌐 Zig | 📅 2023-08-21 - Hobby x86 kernel Zig.
* [TalonFloof/zorroOS](https://github.com/TalonFloof/zorroOS) ⭐ 152 | 🐛 1 | 🌐 Zig | 📅 2025-03-16 - Hobby operating system written in Zig.
* [b0bleet/zvisor](https://github.com/b0bleet/zvisor) ⭐ 147 | 🐛 1 | 🌐 Zig | 📅 2026-11-12 - Zvisor is an open-source hypervisor written in the Zig programming language, which provides a modern and efficient approach to systems programming.
* [CascadeOS/CascadeOS](https://github.com/CascadeOS/CascadeOS) ⭐ 128 | 🐛 13 | 🌐 Zig | 📅 2026-08-15 - General purpose operating system targeting standard desktops and laptops.
* [pbui-project/pbui-main](https://github.com/pbui-project/pbui-main) ⭐ 100 | 🐛 19 | 🌐 Zig | 📅 2021-07-14 - The PBUI (POSIX-compliant BSD/Linux Userland Implementation) project is a free and open source project intended to implement some standard library toolsets in the Zig programming language.
* [nrdmn/uefi-examples](https://github.com/nrdmn/uefi-examples) ⭐ 86 | 🐛 2 | 🌐 Zig | 📅 2023-08-22 - UEFI examples in Zig.
* [davidgm94/birth](https://github.com/davidgm94/birth) ⚠️ Archived - Rise: an attempt to write a better operating system.
* [iguessthislldo/georgios](https://github.com/iguessthislldo/georgios) ⭐ 56 | 🐛 1 | 🌐 Zig | 📅 2025-10-26 - Hobby Operating System.
* [rafaelbreno/zig-os](https://github.com/rafaelbreno/zig-os) ⭐ 56 | 🐛 0 | 🌐 Zig | 📅 2026-06-09 - A simple OS written in Zig following Philipp Oppermann's posts [Writing an OS in Rust](https://os.phil-opp.com/).
* [sjdh02/trOS](https://github.com/sjdh02/trOS) ⭐ 55 | 🐛 0 | 🌐 Zig | 📅 2019-03-14 - Tiny aarch64 baremetal OS thingy.
* [nrdmn/uefi-paint](https://github.com/nrdmn/uefi-paint) ⭐ 51 | 🐛 0 | 🌐 Zig | 📅 2019-09-20 - UEFI-bootable touch paint app.
* [momumi/x86-zig](https://github.com/momumi/x86-zig) ⭐ 31 | 🐛 1 | 🌐 Zig | 📅 2021-04-30 - Library for assembling x86 in Zig (WIP).
* [NoamRothschild/hypervisor](https://github.com/NoamRothschild/hypervisor) ⭐ 23 | 🐛 0 | 🌐 Zig | 📅 2026-11-28 - A type 1 hypervisor for Intel VT-x, written from scratch in Zig, that boots an unmodified Linux kernel to a userspace shell. AI-assisted.
* [DorianXGH/Lukarnel](https://github.com/DorianXGH/Lukarnel) ⭐ 22 | 🐛 1 | 🌐 Zig | 📅 2020-06-12 - A microkernel in Zig with rust microservices.
* [liampwll/zig-efi-os](https://github.com/liampwll/zig-efi-os) ⭐ 16 | 🐛 0 | 🌐 Zig | 📅 2020-05-22 - Zig-efi-os.
* [jacobperron/rclzig](https://github.com/jacobperron/rclzig) ⭐ 14 | 🐛 1 | 🌐 Zig | 📅 2022-05-16 - ROS 2 client library in Zig.
* [ZeeBoppityZagZiggity/ZBZZ.OS](https://github.com/ZeeBoppityZagZiggity/ZBZZ.OS) ⭐ 13 | 🐛 1 | 🌐 Zig | 📅 2020-04-26 - An operating system built with RISCV and Zig.
* [coderonion/MinimalRoboticsPlatform](https://github.com/coderonion/MinimalRoboticsPlatform) ⭐ 4 | 🐛 0 | 🌐 Zig | 📅 2023-05-20 - MRP is a minimal microkernel that supports the most fundamental robotic domains. It's thought for highly integrated robotics development.
* [pedronaugusto/lookout](https://github.com/pedronaugusto/lookout) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-11-29 - A file-system watcher for Zig: one Watcher type over each platform's own notification interface, and a polling backend that needs nothing from the kernel. AI-assisted.
* [a1393323447/zcore-os](https://github.com/a1393323447/zcore-os) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2024-04-15 - A RISC-V OS written in Zig. rCore-OS translated in Zig language.
* [pedronaugusto/conduit](https://github.com/pedronaugusto/conduit) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-11-29 - Starts child processes and gives them pseudo-terminals, on a pty in their own session with a window size, or on pipes killed and reaped with a deadline. AI-assisted.
* [javiorfo/zig-syslinfo](https://github.com/javiorfo/zig-syslinfo) - Linux sysinfo Zig library.

### Compilers and Interpreters

* [Aro](https://github.com/Vexu/arocc) ⭐ 1,871 | 🐛 60 | 🌐 Zig | 📅 2026-11-12 - A C compiler with the goal of providing fast compilation and low memory usage with good diagnostics.
* [buzz](https://github.com/buzz-language/buzz) ⭐ 1,550 | 🐛 80 | 🌐 Zig | 📅 2026-11-01 - A small/lightweight statically typed scripting language.
* [fubark/cyber](https://github.com/fubark/cyber) ⭐ 1,521 | 🐛 37 | 🌐 Zig | 📅 2025-12-21 - Fast and concurrent scripting.
* [Vexu/bog](https://github.com/Vexu/bog) ⭐ 606 | 🐛 6 | 🌐 Zig | 📅 2025-03-10 - Small, strongly typed, embeddable language.
* [squeek502/zua](https://github.com/squeek502/zua) ⭐ 212 | 🐛 0 | 🌐 Zig | 📅 2024-03-10 - An implementation of Lua 5.1 in Zig, for learning purposes.
* [Fun](https://github.com/omdxp/fun) ⭐ 201 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-28 - A statically-typed language that transpiles to C, combining safety and performance with C's efficiency.
* [Element 0](https://github.com/Element0Lang/element-0) ⭐ 32 | 🐛 4 | 🌐 Zig | 📅 2026-10-24 - A small embeddable Lisp dialect written in Zig.
* [fury](https://github.com/fury-lang/fury) ⭐ 15 | 🐛 10 | 🌐 Zig | 📅 2025-03-11 - A gradual, safe systems language.
* [zish](https://github.com/rotkonetworks/zish) ⭐ 13 | 🐛 3 | 🌐 Zig | 📅 2026-11-30 - An opinionated shell written in Zig.
* [dawk](https://codeberg.org/triallax/dawk) - Reasonably fast POSIX-compliant AWK implementation with good diagnostics.

### Emulators

* [fengb/fundude](https://github.com/fengb/fundude) ⚠️ Archived - Gameboy emulator: Zig -> WebAssembly.
* [Ronsor/riscv-zig](https://github.com/Ronsor/riscv-zig) ⭐ 55 | 🐛 0 | 🌐 Zig | 📅 2025-11-13 - A RISC-V emulator written in Zig.
* [paoda/zba](https://github.com/paoda/zba) ⭐ 49 | 🐛 0 | 🌐 Zig | 📅 2026-03-02 - Game Boy Advance Emulator. Yes, I'm awful with project names.
* [ringtailsoftware/zig-minirv32](https://github.com/ringtailsoftware/zig-minirv32) ⭐ 43 | 🐛 0 | 🌐 Zig | 📅 2025-10-26 - Zig RISC-V emulator with Linux and baremetal examples.
* [isaachier/gbemu](https://github.com/isaachier/gbemu) ⭐ 25 | 🐛 0 | 🌐 Zig | 📅 2019-09-25 - Zig Game Boy emulator.
* [leecannon/zriscv](https://github.com/leecannon/zriscv) ⚠️ Archived - RISC-V emulator in Zig.
* [tiehuis/zig-gameboy](https://github.com/tiehuis/zig-gameboy) ⭐ 14 | 🐛 0 | 🌐 Zig | 📅 2019-05-29 - A gameboy emulator in Zig.
* [GrooveStomp/chip8-zig](https://github.com/GrooveStomp/chip8-zig) ⭐ 9 | 🐛 0 | 🌐 Zig | 📅 2020-04-22 - A CHIP-8 emulator written in Zig.
* [jtgoen/zig-chip-8](https://github.com/jtgoen/zig-chip-8) ⭐ 3 | 🐛 1 | 🌐 Zig | 📅 2024-12-30 - Zig Implementation of a Chip-8 Emulator.
* [emekoi/c8](https://github.com/emekoi/c8) ⚠️ Archived - Chip 8 emulator in Zig.
* [omdxp/chip8](https://github.com/omdxp/chip8) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2025-06-21 - Chip8 Emulator in Zig.

### Kernel and Containers

* [zbpf](https://github.com/tw4452852/zbpf) ⭐ 286 | 🐛 5 | 🌐 Zig | 📅 2026-04-19 - Writing eBPF in Zig.
* [oci-spec-zig](https://github.com/navidys/oci-spec-zig) ⭐ 13 | 🐛 0 | 🌐 Zig | 📅 2026-06-22 - OCI (Open Container Initiative) runtime, image and distribution spec in Zig.

## Network & Web

### Network

* [sleep3r/mtproto.zig](https://github.com/sleep3r/mtproto.zig) ⭐ 1,995 | 🐛 8 | 🌐 Zig | 📅 2026-10-01 - High-performance Telegram MTProto proxy written in Zig.
* [karlseguin/http.zig](https://github.com/karlseguin/http.zig) ⭐ 1,641 | 🐛 15 | 🌐 Zig | 📅 2026-11-28 - An HTTP/1.1 server for Zig.
* [tardy-org/zzz](https://github.com/tardy-org/zzz) ⭐ 801 | 🐛 19 | 🌐 Zig | 📅 2026-11-18 - A framework for writing performant and reliable networked services in Zig. Supports HTTP and HTTPS.
* [Vexu/routez](https://github.com/Vexu/routez) ⚠️ Archived - HTTP server for Zig.
* [muhammad-fiaz/httpx.zig](https://github.com/muhammad-fiaz/httpx.zig) ⭐ 115 | 🐛 3 | 🌐 Zig | 📅 2026-11-18 - Production-ready HTTP/1.x/2/3 client and server runtime for Zig with proxy support, concurrency, and protocol primitives.
* [ducdetronquito/h11](https://github.com/ducdetronquito/h11) ⚠️ Archived - I/O-free HTTP/1.1 implementation inspired by hyper/h11.
* [YUX/floo](https://github.com/YUX/floo) ⭐ 62 | 🐛 1 | 🌐 Zig | 📅 2026-08-19 - High-throughput, token-authenticated tunneling built in Zig. Multiplexes TCP and UDP services through a Noise-protected transport with 29+ Gbit/s encrypted throughput.
* [Vexu/zuri](https://github.com/Vexu/zuri) ⚠️ Archived - URI parser for Zig.
* [williamw520/zigjr](https://github.com/williamw520/zigjr) ⭐ 50 | 🐛 1 | 🌐 Zig | 📅 2025-12-19 - A lightweight Zig library for building JSON-RPC 2.0 applications.
* [lun-4/zigdig](https://github.com/lun-4/zigdig) ⭐ 46 | 🐛 1 | 🌐 Zig | 📅 2026-02-20 - Naive dns client library in Zig.
* [Nyarum/zigtgshka](https://github.com/Nyarum/zigtgshka) ⭐ 36 | 🐛 13 | 🌐 Zig | 📅 2025-05-27 - Memory-safe, high-performance Telegram Bot API library for Zig with zero-cost abstractions and comprehensive examples.
* [rktr1998/zig-wol](https://github.com/rktr1998/zig-wol) ⭐ 36 | 🐛 9 | 🌐 Zig | 📅 2026-07-19 - Wake-on-lan CLI written in Zig.
* [ringtailsoftware/misshod](https://github.com/ringtailsoftware/misshod) ⭐ 32 | 🐛 0 | 🌐 Zig | 📅 2025-01-06 - Experimental minimalist SSH client and server in Zig.
* [Thomvanoorschot/wire](https://github.com/Thomvanoorschot/wire) ⭐ 26 | 🐛 0 | 🌐 Zig | 📅 2025-05-27 - Basic TCP Server/Client able to run concurrently on a single thread.
* [vascocosta/zircon](https://github.com/vascocosta/zircon) ⭐ 25 | 🐛 2 | 🌐 Zig | 📅 2026-05-14 - A simple IRC library written in Zig.
* [lun-4/ziget](https://github.com/lun-4/ziget) ⭐ 24 | 🐛 1 | 🌐 Zig | 📅 2026-06-29 - Simple wget in Zig without libc.
* [euantorano/ip.zig](https://github.com/euantorano/ip.zig) ⭐ 22 | 🐛 0 | 🌐 Zig | 📅 2019-10-31 - A Zig library for working with IP Addresses.
* [marler8997/netpunch](https://github.com/marler8997/netpunch) ⭐ 21 | 🐛 0 | 🌐 Zig | 📅 2024-10-06 - Punch Protocol.
* [zquic](https://github.com/ch4r10t33r/zquic) ⭐ 18 | 🐛 3 | 🌐 Zig | 📅 2026-07-10 - QUIC transport protocol (RFC 9000/9001/9002) with HTTP/3 and QPACK support, written in pure Zig with zero C dependencies.
* [Thomvanoorschot/async\_zocket](https://github.com/Thomvanoorschot/async_zocket) ⭐ 14 | 🐛 0 | 🌐 Zig | 📅 2025-07-31 - Async WebSocket library for Zig, able to run concurrently on a single thread.
* [zig-nostr/nostr](https://github.com/zig-nostr/nostr) ⭐ 14 | 🐛 2 | 🌐 Zig | 📅 2026-10-11 - The Nostr protocol natively in Zig: secp256k1/Schnorr keys, events, relay transport with the outbox model, a local-first LMDB event store, NIP-46 remote signing, and more.
* [cocky-punch/raft](https://github.com/cocky-punch/raft) ⭐ 13 | 🐛 0 | 🌐 Zig | 📅 2025-11-24 - Raft consensus algorithm implemented in Zig.
* [connectFree/ZigZag](https://github.com/connectFree/ZigZag) ⭐ 12 | 🐛 0 | 📅 2018-10-16 - Noise Framework implementation in Zig Language for use in EVER/IP and WireGuard.
* [gernest/url](https://github.com/gernest/url) ⭐ 7 | 🐛 0 | 🌐 Zig | 📅 2019-10-24 - This is RFC 3986 compliant url parser for Zig.
* [g41797/beanstalkz](https://github.com/g41797/beanstalkz) ⭐ 7 | 🐛 0 | 🌐 Zig | 📅 2026-06-18 - Thread-safe client library for [beanstalkd](https://pmatseykanets.github.io/beanstalkd-docs/), a queue for background job processing.
* [zigtls](https://github.com/Geun-Oh/zigtls) ⭐ 7 | 🐛 0 | 🌐 Zig | 📅 2026-03-04 - Zig-native TLS Implementation library for edge/load-balancer event loops, with BoGo strict, interop, and reliability gates.
* [remeh/statsd-zig](https://github.com/remeh/statsd-zig) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2025-03-19 - Basic DogStatsD UDP/UDS server supporting gauges and counters and sending these metrics to Datadog.
* [zig-nostr/deed](https://github.com/zig-nostr/deed) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2026-10-11 - Fastest and smallest nostr command line, built for AI agents and humans. AI-assisted.
* [ANODs/blackwall](https://github.com/ANODs/blackwall) ⭐ 5 | 🐛 7 | 🌐 Zig | 📅 2026-11-30 - VPN client for macOS, Windows, Linux and Android with its own TCP/IP stack, TLS 1.3, REALITY, VLESS, Trojan, VMess and Shadowsocks, and a route per application. AI-generated.
* [guanchzhou/zig-telegram](https://github.com/guanchzhou/zig-telegram) ⭐ 3 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Telegram Bot API 10.3 client, pure-Zig MTProto 2.0 core, and TDLib bridge for Zig 0.17. AI-assisted.
* [mstroecker/zig-robotstxt](https://github.com/mstroecker/zig-robotstxt) ⭐ 2 | 🐛 1 | 🌐 Zig | 📅 2019-11-09 - Lightweight Docker image for serving a disallow robots.txt file using the Zig programming language.
* [guanchzhou/zig-klient](https://github.com/guanchzhou/zig-klient) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-11-30 - Kubernetes client library for Zig. AI-assisted.
* [zora](https://github.com/user529/zora) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-17 - Telegram bot server that runs hot-reloadable Lua 5.4 rules, with coroutine-based async I/O, SQLite-backed state, and a durable scheduler. Targets Linux and FreeBSD.
* [zat.dev/zat](https://tangled.org/zat.dev/zat) - AT Protocol building blocks for zig.
* [zigcord](https://codeberg.org/lipfang/zigcord) - Typed Discord API for Zig.

### Browser

* [lightpanda-io/browser](https://github.com/lightpanda-io/browser) ⭐ 42,783 | 🐛 104 | 🌐 Zig | 📅 2026-11-30 - Headless browser designed for AI and automation.

### Web Framework

* [zigzap/zap](https://github.com/zigzap/zap) ⚠️ Archived - Blazingly fast web backends in Zig.
* [kristoff-it/zine](https://github.com/kristoff-it/zine) ⭐ 1,648 | 🐛 67 | 🌐 Zig | 📅 2026-10-30 - Static Site Generator written in Zig.
* [jetzig-framework/jetzig](https://github.com/jetzig-framework/jetzig) ⭐ 1,521 | 🐛 40 | 🌐 Zig | 📅 2026-06-12 - Jetzig is a web framework written in Zig.
* [cztomsik/tokamak](https://github.com/cztomsik/tokamak) ⭐ 648 | 🐛 5 | 🌐 Zig | 📅 2026-11-10 - Web framework that leverages dependency injection for clean, modular application development.
* [karlseguin/websocket.zig](https://github.com/karlseguin/websocket.zig) ⭐ 529 | 🐛 10 | 🌐 Zig | 📅 2026-11-22 - A WebSocket implementation for Zig.
* [ziex-dev/ziex](https://github.com/ziex-dev/ziex) ⭐ 432 | 🐛 31 | 🌐 Zig | 📅 2026-11-30 - A full-stack web framework for Zig. [ziex.dev](https://ziex.dev).
* [zon-dev/zinc](https://github.com/zon-dev/zinc) ⭐ 189 | 🐛 1 | 🌐 Zig | 📅 2026-11-23 - Zinc is a web framework written in pure Zig with a focus on high performance, usability, security, and extensibility.
* [nikneym/ws](https://github.com/nikneym/ws) ⭐ 70 | 🐛 5 | 🌐 Zig | 📅 2024-02-22 - WebSocket library for Zig ⚡.
* [floscodes/zerve](https://github.com/floscodes/zerve) ⭐ 68 | 🐛 0 | 🌐 Zig | 📅 2026-04-06 - A simple framework for writing web services in Zig.
* [llllOllOOll/spider](https://github.com/llllOllOOll/spider) ⭐ 55 | 🐛 0 | 🌐 C | 📅 2026-11-29 - A web framework for Zig with a focus on ergonomics and performance.
* [shritesh/zigfmt-web](https://github.com/shritesh/zigfmt-web) ⭐ 43 | 🐛 2 | 🌐 HTML | 📅 2020-01-07 - Zig fmt on the web.
* [leroycep/zig-jwt](https://github.com/leroycep/zig-jwt) ⭐ 42 | 🐛 2 | 🌐 Zig | 📅 2025-08-21 - JSON Web Tokens for Zig.
* [uzyn/passcay](https://github.com/uzyn/passcay) ⭐ 42 | 🐛 1 | 🌐 Zig | 📅 2026-06-23 - Secure Passkey authentication (WebAuthn) library for Zig.
* [im-ng/zero](https://github.com/im-ng/zero) ⭐ 36 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Simple and opinionated web framework written in Zig and aims to make microservices development in Zig easier.
* [deatil/zig-jwt](https://github.com/deatil/zig-jwt) ⭐ 22 | 🐛 0 | 🌐 Zig | 📅 2026-11-18 - A JWT(JSON Web Token) library for Zig.
* [by-nir/aws-lambda-zig](https://github.com/by-nir/aws-lambda-zig) ⭐ 21 | 🐛 1 | 🌐 Zig | 📅 2026-10-12 - Super-fast AWS Lambda runtime for Zig.
* [kivikakk/htmlentities.zig](https://github.com/kivikakk/htmlentities.zig) ⭐ 14 | 🐛 0 | 🌐 Zig | 📅 2026-02-01 - HTML entity data for Zig.
* [deatil/zig-totp](https://github.com/deatil/zig-totp) ⭐ 11 | 🐛 0 | 🌐 Zig | 📅 2026-10-05 - A TOTP(Time-based One-Time Password) library for Zig.
* [h0rv/zchema](https://github.com/h0rv/zchema) ⭐ 4 | 🐛 0 | 🌐 Zig | 📅 2026-11-03 - Typed JSON APIs with validation and OpenAPI 3.1 generation, built on std.http.Server. AI-assisted.
* [deatil/zig-paseto](https://github.com/deatil/zig-paseto) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2026-11-18 - A PASETO (Platform-Agnostic SEcurity TOkens) library for Zig.
* [GuneshRaj/zigar](https://github.com/GuneshRaj/zigar) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2025-12-13 - Zigar is a web application framework for Zig that supports ASP / JSP-like template syntax with ASP-style tags.
* [deatil/zig-vin](https://github.com/deatil/zig-vin) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-11-30 - A template render library like jinja2 for zig. AI-assisted.
* [weebsocket](https://codeberg.org/lipfang/weebsocket) - WebSocket client for Zig, with minimal allocation and a `std.http`-like API.
* [brmassa/liquidz](https://gitlab.com/brmassa/liquidz) - A [Liquid template language](https://shopify.github.io/liquid/) implementation in Zig.

### Web3 Framework

* [Syndica/sig](https://github.com/Syndica/sig) ⭐ 413 | 🐛 91 | 🌐 Zig | 📅 2026-07-31 - A Solana Zig RPC Client implementation.
* [lithdew/rheia](https://github.com/lithdew/rheia) ⭐ 292 | 🐛 6 | 🌐 Zig | 📅 2022-02-28 - A Blockchain written in Zig.
* [okcontract/oksolc](https://github.com/okcontract/oksolc) ⭐ 123 | 🐛 7 | 🌐 Zig | 📅 2026-11-24 - A Solidity compiler written in Zig that targets byte-for-byte compatibility with solc 0.8.36 to 0.8.39 on its supported path, optimized via-IR compilation through Standard JSON. AI-assisted.
* [Raiden1411/zabi](https://github.com/Raiden1411/zabi) ⭐ 118 | 🐛 8 | 🌐 Zig | 📅 2026-05-26 - Zabi aims to add support for interacting with Ethereum or any compatible EVM based chain.
* [blockblaz/zeam](https://github.com/blockblaz/zeam) ⭐ 98 | 🐛 105 | 🌐 Zig | 📅 2026-07-23 - A [Beam Chain](https://github.com/blockblaz/zeam/blob/main/resources/beam.md) ⭐ 98 | 🐛 105 | 🌐 Zig | 📅 2026-07-23 written in Zig.
* [keep-starknet-strange/ziggy-starkdust](https://github.com/keep-starknet-strange/ziggy-starkdust) ⭐ 88 | 🐛 18 | 🌐 Zig | 📅 2024-08-20 - A Zig implementation of Cairo VM for Cairo, the STARK powered provable language.
* [StrobeLabs/eth.zig](https://github.com/StrobeLabs/eth.zig) ⭐ 87 | 🐛 28 | 🌐 C | 📅 2026-11-25 - Pure Zig Ethereum client library. Zero dependencies, comptime-first.
* [jsign/verkle-crypto](https://github.com/jsign/verkle-crypto) ⭐ 43 | 🐛 0 | 🌐 Zig | 📅 2024-06-14 - Cryptography for Ethereum Verkle Trees.
* [zen-eth/zig-libp2p](https://github.com/zen-eth/zig-libp2p) ⭐ 40 | 🐛 7 | 🌐 Zig | 📅 2026-07-27 - Zig implementation of [libp2p](https://libp2p.io/), a modular network stack that allows you to build your own peer-to-peer applications.
* [blockblaz/ssz.zig](https://github.com/blockblaz/ssz.zig) ⭐ 34 | 🐛 17 | 🌐 Zig | 📅 2026-10-05 - A Zig implementation of the [SSZ serialization protocol](https://github.com/ethereum/eth2.0-specs/blob/dev/ssz/simple-serialize.md) ⭐ 3,980 | 🐛 116 | 🌐 Python | 📅 2026-11-30.
* [iskyd/walle](https://github.com/iskyd/walle) ⭐ 26 | 🐛 5 | 🌐 Zig | 📅 2025-04-11 - A Bitcoin Wallet written in Zig.
* [omerfirmak/zevm](https://github.com/omerfirmak/zevm) ⭐ 22 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - An alpha Ethereum Virtual Machine in Zig that dispatches opcodes with threaded code, usable as a library with a pluggable state backend. AI-assisted.
* [ch4r10t33r/zigeth](https://github.com/ch4r10t33r/zigeth) ⭐ 21 | 🐛 16 | 🌐 Zig | 📅 2026-07-07 - Zig package to interact with Ethereum (inspired from alloy-rs).
* [blockblaz/hash-zig](https://github.com/blockblaz/hash-zig) ⭐ 11 | 🐛 2 | 🌐 Zig | 📅 2026-03-06 - A pure Zig implementation of hash based signatures inspired from the rust implementation.
* [zen-eth/multiformats-zig](https://github.com/zen-eth/multiformats-zig) ⭐ 9 | 🐛 4 | 🌐 Zig | 📅 2026-06-29 - This is the Zig implementation of the multiformats [spec](https://github.com/multiformats/multiformats) ⭐ 580 | 🐛 20 | 📅 2025-04-28.
* [Ultra-Code/recblock](https://github.com/Ultra-Code/recblock) ⭐ 9 | 🐛 1 | 🌐 Zig | 📅 2026-04-23 - Blockchain for a record management and money transfer system.
* [cryptuon/zig-evm](https://github.com/cryptuon/zig-evm) ⭐ 8 | 🐛 1 | 🌐 Zig | 📅 2026-07-16 - A high-performance, embeddable EVM with wave-based parallel transaction execution, work-stealing thread pool, 96+ opcodes, and precompiles (blake2f, BN254, ripemd160). Targets L2/Rollup execution with C/Python/Rust/JS FFI bindings.
* [ryo-zen/zeicoin](https://github.com/ryo-zen/zeicoin) ⭐ 3 | 🐛 1 | 🌐 Zig | 📅 2026-05-22 - A fast and lightweight Layer 1 Blockchain written in Zig.
* [EclesioMeloJunior/libp2p-zig](https://github.com/EclesioMeloJunior/libp2p-zig) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2023-08-19 - A [libp2p](https://libp2p.io/) written in Zig.
* [gballet/zevem](https://github.com/gballet/zevem/) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2025-12-12 - Ethereum Virtual Machine written in Zig.

### WebAssembly

* [zware](https://github.com/malcolmstill/zware) ⭐ 415 | 🐛 18 | 🌐 Zig | 📅 2026-06-21 - Zig WebAssembly Runtime Engine. zware is a library for executing WebAssembly embedded in [Zig](https://ziglang.org/) programs.
* [mitchellh/zig-js](https://github.com/mitchellh/zig-js) ⭐ 290 | 🐛 5 | 🌐 Zig | 📅 2026-04-17 - Access the JS host environment from Zig compiled to WebAssembly.
* [zwasm](https://github.com/zwasm/zwasm) ⭐ 212 | 🐛 110 | 🌐 Zig | 📅 2026-11-29 - From-scratch WebAssembly runtime in Zig. Full WebAssembly 3.0 with 100% spec conformance, WASI 0.1/0.2/0.3, and interpreter + JIT (arm64/x86\_64) + AOT backends.
* [zig-wasm-dom](https://github.com/shritesh/zig-wasm-dom) ⭐ 163 | 🐛 3 | 🌐 Zig | 📅 2023-01-05 - Zig + WebAssembly + JS + DOM.
* [wazm](https://github.com/fengb/wazm) ⚠️ Archived - WebAssembly Zig Machine.
* [sleibrock/zigtoys](https://github.com/sleibrock/zigtoys) ⭐ 120 | 🐛 0 | 🌐 Zig | 📅 2024-07-08 - All about Zig + WebAssembly and seeing what we can do. [sleibrock.github.io/zigtoys/](https://sleibrock.github.io/zigtoys/).
* [zig-wasi](https://github.com/andrewrk/zig-wasi) ⭐ 115 | 🐛 0 | 🌐 C | 📅 2023-04-06 - Minimal WASI Interpreter.
* [zigwasm/wasmtime-zig](https://github.com/zigwasm/wasmtime-zig) ⭐ 85 | 🐛 4 | 🌐 Zig | 📅 2022-08-19 - Zig embedding of Wasmtime.
* [ringtailsoftware/zig-wasm-audio-framebuffer](https://github.com/ringtailsoftware/zig-wasm-audio-framebuffer) ⭐ 79 | 🐛 0 | 🌐 C++ | 📅 2025-10-24 - Examples of integrating Zig and WebAssembly (and C) for audio and graphics on the web (including DOOM).
* [meheleventyone/zig-wasm-test](https://github.com/meheleventyone/zig-wasm-test) ⭐ 57 | 🐛 2 | 🌐 Zig | 📅 2024-07-03 - A minimal WebAssembly example using Zig's build system.
* [andrewrk/lua-in-the-browser](https://github.com/andrewrk/lua-in-the-browser) ⭐ 35 | 🐛 2 | 🌐 C | 📅 2019-05-16 - Using Zig to build lua for webassembly.
* [zigwasm/wasm-zig](https://github.com/zigwasm/wasm-zig) ⭐ 29 | 🐛 2 | 🌐 Zig | 📅 2023-08-22 - Common WebAssembly runtime binding to C API.
* [oltdaniel/zig-js-interplay](https://github.com/oltdaniel/zig-js-interplay) ⭐ 6 | 🐛 0 | 🌐 TypeScript | 📅 2024-07-17 - Seamless integration of Zig and JavaScript in WebAssembly.

## Data & Science

### Database

* [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle) ⭐ 17,526 | 🐛 111 | 🌐 Zig | 📅 2026-11-30 - The distributed financial accounting database designed for mission critical safety and performance. [tigerbeetle.com](https://tigerbeetle.com/).
* [vrischmann/zig-sqlite](https://github.com/vrischmann/zig-sqlite) ⭐ 627 | 🐛 5 | 🌐 C | 📅 2026-11-06 - Zig-SQLite is a small wrapper around SQLite's C API, making it easier to use with Zig.
* [karlseguin/pg.zig](https://github.com/karlseguin/pg.zig) ⭐ 608 | 🐛 8 | 🌐 Zig | 📅 2026-11-22 - Native PostgreSQL driver / client for Zig.
* [antflydb/antfly](https://github.com/antflydb/antfly) ⭐ 530 | 🐛 62 | 🌐 Zig | 📅 2026-11-30 - A search-and-inference database written in Zig, with full-text, vector and graph indexes over the same table. AI-assisted.
* [kristoff-it/zig-okredis](https://github.com/kristoff-it/zig-okredis) ⭐ 295 | 🐛 3 | 🌐 Zig | 📅 2026-07-18 - Zero-allocation Client for Redis 6+.
* [kristoff-it/redis-cuckoofilter](https://github.com/kristoff-it/redis-cuckoofilter) ⭐ 230 | 🐛 4 | 🌐 Zig | 📅 2020-03-05 - Hashing-function agnostic Cuckoo filters for Redis.
* [karlseguin/zuckdb.zig](https://github.com/karlseguin/zuckdb.zig) ⭐ 193 | 🐛 2 | 🌐 C | 📅 2026-10-04 - A DuckDB driver for Zig.
* [speed2exe/myzql](https://github.com/speed2exe/myzql) ⭐ 83 | 🐛 2 | 🌐 Zig | 📅 2026-11-21 - MySQL and MariaDB driver in native Zig.
* [leroycep/sqlite-zig](https://github.com/leroycep/sqlite-zig) ⭐ 69 | 🐛 2 | 🌐 C | 📅 2024-04-23 - This repository has Zig bindings for SQLite. It tries to make the SQLite c API more Ziggish.
* [seqor/seqor](https://github.com/seqor/seqor) ⭐ 69 | 🐛 2 | 🌐 Zig | 📅 2026-11-23 - Seqor is a cost-effective, Loki compatible database for logs.
* [nDimensional/zig-sqlite](https://github.com/nDimensional/zig-sqlite) ⭐ 61 | 🐛 1 | 🌐 Zig | 📅 2026-10-02 - Simple, low-level, explicitly-typed SQLite bindings for Zig.
* [mailmug/zentropy](https://github.com/mailmug/zentropy) ⭐ 53 | 🐛 5 | 🌐 Zig | 📅 2025-11-18 - High-performance, lightweight key-value store (Redis alternative).
* [zeno-core/zeno](https://github.com/zeno-core/zeno) ⭐ 28 | 🐛 2 | 🌐 Zig | 📅 2026-10-16 - High-performance embedded key-value storage engine with ART index, WAL, and sharded concurrency.
* [Axion](https://github.com/YUX/axion) ⭐ 27 | 🐛 2 | 🌐 Zig | 📅 2025-12-03 - High-Performance, Embeddable Storage Engine for Zig & SQLite.
* [mjoerussell/zdb](https://github.com/mjoerussell/zdb) ⭐ 27 | 🐛 6 | 🌐 Zig | 📅 2024-02-15 - A library for interacting with databases in Zig.
* [lispking/kvdb](https://github.com/lispking/kvdb) ⭐ 21 | 🐛 1 | 🌐 Zig | 📅 2026-04-06 - A lightweight, high-performance embedded key-value database written in Zig.
* [vrischmann/zig-cassandra](https://github.com/vrischmann/zig-cassandra) ⭐ 16 | 🐛 1 | 🌐 Zig | 📅 2026-04-13 - Client for Cassandra 2.1+.
* [thanos/couchbase-zig-client](https://github.com/thanos/couchbase-zig-client) ⭐ 2 | 🐛 11 | 🌐 Zig | 📅 2026-01-22 - A wrapper around Couchbase's c library libcoucbase.
* [pedronaugusto/chronicle](https://github.com/pedronaugusto/chronicle) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-29 - An append-only event log for Zig, where a journal is a directory of segment files holding one JSON object per line. AI-assisted.

### Linear Algebra

* [kooparse/zalgebra](https://github.com/kooparse/zalgebra) ⭐ 335 | 🐛 1 | 🌐 Zig | 📅 2026-10-14 - Linear algebra library for games and real-time graphics.
* [ziglibs/zlm](https://github.com/ziglibs/zlm) ⭐ 282 | 🐛 7 | 🌐 Zig | 📅 2026-10-25 - Zig linear mathematics.
* [Laremere/alg](https://github.com/Laremere/alg) ⭐ 33 | 🐛 0 | 🌐 Zig | 📅 2022-01-19 - Algebra for Zig.
* [omaraaa/VecFns](https://github.com/omaraaa/VecFns) ⭐ 29 | 🐛 0 | 🌐 Zig | 📅 2026-09-24 - Automatic Vector Math Functions In Zig.
* [pblischak/zprob](https://github.com/pblischak/zprob) ⭐ 18 | 🐛 0 | 🌐 Zig | 📅 2025-09-01 - A Zig Library for Probability Distributions.
* [BanchouBoo/algae](https://github.com/BanchouBoo/algae) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2022-01-19 - Zig math library focused on game development.
* [JungerBoyo/zmath](https://github.com/JungerBoyo/zmath) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2023-04-02 - Simple linear algebra library written in Zig.
* [MASS4/MEGA4/Math-3D](https://gitlab.com/mass4org/mega4/math-3d) - Multi-precision 3D math library (f16/f32/f64) with vectors, matrices, quaternions, rays, and 2D collision primitives.

### Scientific Computation

* [attron/astroz](https://github.com/ATTron/astroz) ⭐ 276 | 🐛 2 | 🌐 Zig | 📅 2026-11-10 - Spacecraft and Astronomical Toolkit.

### Machine Learning Framework

* [zml](https://github.com/zml/zml) ⭐ 4,359 | 🐛 66 | 🌐 Zig | 📅 2026-11-30 - A high performance machine learning stack for Zig.
* [Zigrad](https://github.com/Marco-Christiani/zigrad) ⭐ 198 | 🐛 14 | 🌐 Zig | 📅 2026-11-29 - A deep learning framework built on an autograd engine with high level abstractions and low level control. Trains neural networks 2.5x faster than PyTorch on Apple Silicon and 1.5x faster on CPU.
* [SilasMarvin/dnns-from-scratch-in-zig](https://github.com/SilasMarvin/dnns-from-scratch-in-zig) ⭐ 81 | 🐛 1 | 🌐 Zig | 📅 2024-08-25 - A very simple implementation of deep neural networks written in the Zig programming language.
* [andrewCodeDev/ZEIN](https://github.com/andrewCodeDev/ZEIN) ⭐ 60 | 🐛 0 | 🌐 Zig | 📅 2024-10-29 - Zig-based implementation of tensors.
* [recursiveGecko/onnxruntime.zig](https://github.com/recursiveGecko/onnxruntime.zig) ⭐ 36 | 🐛 0 | 🌐 Zig | 📅 2026-03-30 - Experimental Zig wrapper for ONNX Runtime with examples (Silero VAD, NSNet2).
* [candrewlee14/zgml](https://github.com/candrewlee14/zgml) ⭐ 13 | 🐛 3 | 🌐 Zig | 📅 2026-06-28 - Tensor library for machine learning, inspired by ggml.
* [myzonerocks/gosslens](https://github.com/myzonerocks/gosslens) ⭐ 8 | 🐛 1 | 🌐 Zig | 📅 2026-11-09 - Real-time visual plumbing for agents, with a from-scratch ONNX engine that runs published models on device. AI-assisted.
* [maihd/zten](https://github.com/maihd/zten) ⭐ 6 | 🐛 0 | 🌐 Zig | 📅 2025-01-16 - Tensor library for Zig, based on ggml.
* [ggml-zig](https://github.com/codingonion/ggml-zig) - A replacement for [ggml: Tensor library for machine learning](https://github.com/ggerganov/ggml) ⭐ 16,261 | 🐛 391 | 🌐 C++ | 📅 2026-11-26 written in Zig.

### Large Language Model

* [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) ⭐ 8,243 | 🐛 113 | 🌐 Zig | 📅 2026-10-08 - Fastest, smallest, and fully autonomous AI assistant infrastructure written in Zig.
* [ddalcu/mlx-serve](https://github.com/ddalcu/mlx-serve) ⭐ 2,695 | 🐛 100 | 🌐 Zig | 📅 2026-11-30 - Native LLM inference server for Apple Silicon (MLX + GGUF) with OpenAI- and Anthropic-compatible APIs; ships MLX Core, a macOS menu-bar app. MIT.
* [cgbur/LLaMa2.zig](https://github.com/cgbur/llama2.zig) ⭐ 226 | 🐛 2 | 🌐 Zig | 📅 2026-08-02 - Inference LLaMA 2 in one file of pure Zig.
* [renerocksai/gpt4all.zig](https://github.com/renerocksai/gpt4all.zig) ⭐ 93 | 🐛 0 | 🌐 C | 📅 2023-08-11 - Zig build for a terminal-based chat client for an assistant-style large language model with \~800k GPT-3.5-Turbo Generations based on LLaMA.
* [CogitatorTech/zigformer](https://github.com/CogitatorTech/zigformer) ⭐ 52 | 🐛 1 | 🌐 Zig | 📅 2026-10-03 - ZigFormer is a transformer-based LLM implemented in pure Zig.
* [clebert/LLaMa2.zig](https://github.com/clebert/llama2.zig) ⚠️ Archived - Inference LLaMA 2 in pure Zig.
* [ollama-zig](https://github.com/dravenk/ollama-zig) ⭐ 39 | 🐛 0 | 🌐 Zig | 📅 2025-06-29 - Ollama Zig library.
* [EugenHotaj/zig\_gpt2](https://github.com/EugenHotaj/zig_gpt2) ⭐ 38 | 🐛 0 | 🌐 Zig | 📅 2023-07-24 - Neural Network Inference Engine in Zig. GPT2 inference engine written in Zig. The inference engine can run [NanoGPT](https://github.com/karpathy/nanoGPT) ⭐ 65,227 | 🐛 369 | 🌐 Python | 📅 2025-11-12.
* [cognisoc/zigllm](https://github.com/cognisoc/zigllm) ⭐ 12 | 🐛 1 | 🌐 Zig | 📅 2026-07-02 - Educational: build an LLM in Zig from scratch — tensors to text generation.
* [h0rv/instructor.zig](https://github.com/h0rv/instructor.zig) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-11-05 - Structured LLM output with validation and retries for OpenAI and Anthropic. AI-assisted.
* [h0rv/openai.zig](https://github.com/h0rv/openai.zig) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-11-03 - Generated SDK for the OpenAI API. AI-assisted.
* [SMC17/faiss-zig](https://github.com/SMC17/faiss-zig) ⭐ 1 | 🐛 3 | 🌐 Zig | 📅 2026-11-17 - Pure-Zig vector similarity search; Flat + HNSW + IVFFlat + IVFPQ. AGPL-3.0.
* [SMC17/safetensors-zig](https://github.com/SMC17/safetensors-zig) ⭐ 1 | 🐛 3 | 🌐 Zig | 📅 2026-11-17 - Pure-Zig Hugging Face safetensors reader; \~5x faster than the Rust upstream on Llama-shape parse fixtures. AGPL-3.0.
* [SMC17/tokenizers-zig](https://github.com/SMC17/tokenizers-zig) ⭐ 1 | 🐛 3 | 🌐 Zig | 📅 2026-11-17 - Pure-Zig Hugging Face tokenizers covering BPE / WordPiece / Unigram with full HF Encoding parity, sub-token offsets, and a 600-iter property fuzz. AGPL-3.0.
* [SMC17/vllm-zig](https://github.com/SMC17/vllm-zig) ⭐ 1 | 🐛 2 | 🌐 Zig | 📅 2026-11-18 - LLM serving substrate. Real TinyLlama forward pass through Zig kernels: RoPE + GQA + KV cache + multi-thread SIMD matmul + streaming. AGPL-3.0.
* [guanchzhou/zig-select](https://github.com/guanchzhou/zig-select) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-26 - Budgeted selection of retrieved chunks for LLM context: knapsack packing, score calibration, and diversity. AI-assisted.
* [guanchzhou/zig-diffuse](https://github.com/guanchzhou/zig-diffuse) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-26 - Re-ranking of retrieval scores by diffusion on link and nearest-neighbor graphs. AI-assisted.
* [guanchzhou/zig-lsh](https://github.com/guanchzhou/zig-lsh) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-26 - Cross-polytope and hyperplane LSH with multi-probe for approximate nearest-neighbor search. AI-assisted.
* [guanchzhou/zig-rabitq](https://github.com/guanchzhou/zig-rabitq) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - RaBitQ one- to eight-bit vector codes with error bounds for approximate nearest-neighbor search. AI-assisted.
* [guanchzhou/zig-pq](https://github.com/guanchzhou/zig-pq) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Product quantization, k-means, and IVF-PQ for approximate nearest-neighbor search. AI-assisted.
* [h0rv/anthropic.zig](https://github.com/h0rv/anthropic.zig) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-03 - Generated SDK for the Anthropic API. AI-assisted.
* [h0rv/openresponses.zig](https://github.com/h0rv/openresponses.zig) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-03 - Generated SDK for the Open Responses API specification. AI-assisted.
* [cztomsik/clown-code](https://codeberg.org/cztomsik/clown-code) - AI Coding assistant.

### Machine Learning

* [zerotech-studio/zack](https://github.com/zerotech-studio/zack) ⭐ 151 | 🐛 0 | 🌐 Zig | 📅 2025-11-01 - Backtesting engine for trading strategies, written in Zig.
* [Thomvanoorschot/zigma](https://github.com/Thomvanoorschot/zigma) ⭐ 102 | 🐛 1 | 🌐 Zig | 📅 2025-08-03 - Algorithmic trading framework leveraging Actor based concurrency and a WebAssembly client.

### Encryption

* [gernest/base32](https://github.com/gernest/base32) ⭐ 18 | 🐛 0 | 🌐 Zig | 📅 2025-12-24 - Base32 encoding/decoding for Ziglang.
* [Defense-Exploration-Holdings/crypto-api-ng](https://github.com/Defense-Exploration-Holdings/crypto-api-ng) ⭐ 5 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-28 - Zero-dependency hashing library (MD/SHA/SHA-3/BLAKE/RIPEMD/Whirlpool/Streebog/SM3, HMAC, PBKDF2, HKDF) in Zig, shipped to npm as WebAssembly. AI-generated.
* [deatil/zig-md2](https://github.com/deatil/zig-md2) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-10-03 - A MD2 hash function library for Zig.
* [deatil/zig-md4](https://github.com/deatil/zig-md4) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2026-10-03 - A MD4 hash function library for Zig.
* [deatil/zpem](https://github.com/deatil/zpem) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-11-17 - A pem parse and encode library for Zig.
* [deatil/zig-sm3](https://github.com/deatil/zig-sm3) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-10-03 - A SM3 hash function library for Zig.
* [myzonerocks/gossveil](https://github.com/myzonerocks/gossveil) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2026-11-09 - End-to-end encryption library for messaging applications, written in Zig. No-AI.

### Sensor and Communication Interface

* [MasterQ32/zig-network](https://github.com/MasterQ32/zig-network) ⭐ 645 | 🐛 17 | 🌐 Zig | 📅 2025-12-23 - A smallest-common-subset of socket functions for crossplatform networking, TCP & UDP.
* [ZigEmbeddedGroup/serial](https://github.com/ZigEmbeddedGroup/serial) ⭐ 98 | 🐛 17 | 🌐 Zig | 📅 2026-05-30 - Serial port configuration library for Zig.
* [ringtailsoftware/commy](https://github.com/ringtailsoftware/commy) ⭐ 54 | 🐛 0 | 🌐 Zig | 📅 2026-03-11 - Serial terminal monitor for Linux, Mac and Windows.
* [kdchambers/reel](https://github.com/kdchambers/reel) ⭐ 37 | 🐛 15 | 🌐 Zig | 📅 2024-03-21 - Screen capture software for Linux / Wayland.
* [tetsu-koba/v4l2capture](https://github.com/tetsu-koba/v4l2capture) ⭐ 7 | 🐛 3 | 🌐 Zig | 📅 2025-03-06 - v4l2 video capturer written in Zig.

## Multimedia & Graphics

### GPU Computing

* [Snektron/vulkan-zig](https://github.com/Snektron/vulkan-zig) ⭐ 951 | 🐛 20 | 🌐 Zig | 📅 2026-11-12 - Vulkan binding generator for Zig.
* [hexops/mach-gpu](https://github.com/hexops/mach-gpu) ⭐ 201 | 🐛 0 | 🌐 Zig | 📅 2024-07-08 - Provides a truly cross-platform graphics API for Zig (desktop, mobile, and web) with unified low-level graphics & compute backed by Vulkan, Metal, D3D12, and OpenGL (as a best-effort fallback).
* [hexops/mach-gpu-dawn](https://github.com/hexops/mach-gpu-dawn) ⭐ 146 | 🐛 0 | 🌐 Zig | 📅 2024-07-08 - Google's Dawn WebGPU implementation, cross-compiled with Zig into a single static library.
* [akhildevelops/cudaz](https://github.com/akhildevelops/cudaz) ⭐ 140 | 🐛 0 | 🌐 Zig | 📅 2026-11-27 - Cuda wrapper for interacting with GPUs in Zig.
* [gwenzek/cudaz](https://github.com/gwenzek/cudaz) ⭐ 86 | 🐛 0 | 🌐 C | 📅 2025-11-26 - Toy Cuda wrapper for Zig.
* [Avokadoen/zig\_vulkan](https://github.com/Avokadoen/zig_vulkan) ⭐ 63 | 🐛 93 | 🌐 Zig | 📅 2025-08-15 - Voxel ray tracing using Vulkan compute.
* [ckrowland/simulations](https://github.com/ckrowland/simulations) ⭐ 45 | 🐛 0 | 🌐 Zig | 📅 2025-12-14 - GPU accelerated visual simulations.
* [lennyerik/cutransform](https://github.com/lennyerik/cutransform) ⭐ 30 | 🐛 0 | 🌐 Rust | 📅 2023-09-06 - CUDA kernels in any language supported by LLVM.
* [e253/zig-ocl](https://github.com/e253/zig-ocl) ⭐ 1 | 🐛 0 | 🌐 Zig | 📅 2024-06-15 - Static Zig Build of the OpenCL ICD Loader from Khronos Group.
* [MASS4/MEGA4/GPU](https://gitlab.com/mass4org/mega4/gpu) - Minimal window + GPU device platform layer for Zig built on `SDL3`'s GPU API (`Vulkan`/`Metal`/`D3D12`).

### Graphics Library

* [anomalyco/opentui](https://github.com/anomalyco/opentui) ⭐ 13,965 | 🐛 86 | 🌐 TypeScript | 📅 2026-11-30 - A library for building terminal user interfaces.
* [rockorager/libvaxis](https://github.com/rockorager/libvaxis) ⭐ 2,055 | 🐛 32 | 🌐 Zig | 📅 2026-11-12 - Modern TUI library written in Zig.
* [ziglibs/zgl](https://github.com/ziglibs/zgl) ⭐ 633 | 🐛 4 | 🌐 Zig | 📅 2026-05-26 - Zig OpenGL Wrapper.
* [MasterQ32/SDL.zig](https://github.com/MasterQ32/SDL.zig) ⭐ 449 | 🐛 19 | 🌐 C | 📅 2025-11-25 - A shallow wrapper around SDL that provides object API and error handling.
* [fubark/cosmic](https://github.com/fubark/cosmic) ⭐ 361 | 🐛 17 | 🌐 Zig | 📅 2023-03-20 - A platform for computing and creating applications. [cosmic.ooo](https://www.cosmic.ooo/).
* [vancluever/z2d](https://github.com/vancluever/z2d) ⭐ 315 | 🐛 13 | 🌐 Zig | 📅 2026-11-27 - A pure Zig 2D graphics library.
* [TinyVG/sdk](https://github.com/TinyVG/sdk) ⭐ 304 | 🐛 17 | 🌐 Zig | 📅 2025-06-11 - TinyVG software development kit. [tinyvg.tech/](https://tinyvg.tech/).
* [fabioarnold/nanovg-zig](https://github.com/fabioarnold/nanovg-zig) ⭐ 248 | 🐛 1 | 🌐 C | 📅 2026-01-29 - [NanoVG](https://github.com/memononen/nanovg) ⭐ 5,750 | 🐛 321 | 🌐 C | 📅 2026-02-19 - Zig Version. A small anti-aliased hardware-accelerated vector graphics library. [fabioarnold.github.io/nanovg-zig/](https://fabioarnold.github.io/nanovg-zig/).
* [MasterQ32/zero-graphics](https://github.com/MasterQ32/zero-graphics) ⭐ 182 | 🐛 2 | 🌐 Zig | 📅 2023-02-10 - Application framework based on OpenGL ES 2.0. Runs on desktop machines, Android phones and the web.
* [andrewrk/zig-vulkan-triangle](https://github.com/andrewrk/zig-vulkan-triangle) ⭐ 165 | 🐛 0 | 🌐 Zig | 📅 2026-07-02 - Simple triangle displayed using Vulkan, glfw, and Zig.
* [craftlinks/zig\_learn\_opengl](https://github.com/craftlinks/zig_learn_opengl) ⭐ 157 | 🐛 1 | 🌐 Zig | 📅 2023-03-24 - Follow the Learn-OpenGL book using Zig.
* [ashpil/moonshine](https://github.com/ashpil/moonshine) ⭐ 147 | 🐛 0 | 🌐 Zig | 📅 2026-11-15 - A general purpose ray traced renderer built with Zig + Vulkan.
* [cshenton/learnopengl](https://github.com/cshenton/learnopengl) ⭐ 144 | 🐛 2 | 🌐 Zig | 📅 2021-05-28 - Zig Learn OpenGL.
* [MasterQ32/Zig-OpenGL](https://github.com/MasterQ32/zig-opengl) ⭐ 125 | 🐛 3 | 🌐 C# | 📅 2025-07-26 - OpenGL binding generator based on the OpenGL registry.
* [JonSnowbd/ZT](https://github.com/JonSnowbd/ZT) ⚠️ Archived - A Zig based Imgui Application framework.
* [andrewrk/SDL](https://github.com/andrewrk/SDL) ⭐ 112 | 🐛 1 | 🌐 C | 📅 2026-06-17 - SDL with the build system replaced by Zig. [libsdl.org](https://libsdl.org/).
* [Nelarius/weekend-raytracer-zig](https://github.com/Nelarius/weekend-raytracer-zig) ⭐ 100 | 🐛 1 | 🌐 Zig | 📅 2022-07-11 - A Zig implementation of the "Ray Tracing in One Weekend" book.
* [renerocksai/slides](https://github.com/renerocksai/slides) ⚠️ Archived - This project is both a case study and also marks my first steps in the programming language Zig, towards creating a simple but powerful [imgui](https://github.com/ocornut/imgui/wiki#about-the-imgui-paradigm) ⭐ 77,311 | 🐛 1,209 | 🌐 C++ | 📅 2026-11-30 based, OpenGL-rendered slideshow app in Zig.
* [Thomvanoorschot/zignite](https://github.com/Thomvanoorschot/zignite) ⭐ 43 | 🐛 1 | 🌐 Zig | 📅 2025-07-05 - Simple cross platform rendering engine able to compile to WebAssembly with WebWorkers support.
* [zsdl3](https://github.com/felixuxx/zsdl3) ⭐ 40 | 🐛 6 | 🌐 Zig | 📅 2026-07-05 - SDL3 bindings for Zig.
* [SpexGuy/Zig-Gltf-Display](https://github.com/SpexGuy/Zig-Gltf-Display) ⭐ 36 | 🐛 1 | 🌐 C++ | 📅 2024-03-22 - A program that displays glTF files using Vulkan, written in Zig.
* [zig-plotille](https://github.com/tammoippen/zig-plotille) ⭐ 20 | 🐛 0 | 🌐 Zig | 📅 2026-08-03 - Terminal plotting library using Unicode braille characters.
* [tiehuis/zig-raytrace](https://github.com/tiehuis/zig-raytrace) ⭐ 19 | 🐛 0 | 🌐 Zig | 📅 2024-05-27 - Simple raytracer in Zig.
* [xtxf](https://github.com/charlesrocket/xtxf) ⭐ 18 | 🐛 0 | 🌐 Zig | 📅 2026-07-30 - The Matrix screensaver in Zig.
* [tiehuis/zig-sdl2](https://github.com/tiehuis/zig-sdl2) ⭐ 14 | 🐛 0 | 🌐 Zig | 📅 2019-05-09 - SDL2 bindings for Zig.
* [winksaville/zig-3d-soft-engine](https://github.com/winksaville/zig-3d-soft-engine) ⭐ 4 | 🐛 1 | 🌐 Zig | 📅 2019-03-05 - An attempt to create a 3D engine in software using Zig.
* [pedronaugusto/morse](https://github.com/pedronaugusto/morse) ⭐ 0 | 🐛 0 | 🌐 Zig | 📅 2026-11-29 - Writes terminal control sequences and parses the bytes a terminal sends back: keys, mouse reports, and the replies to questions a program asks. AI-assisted.
* [river](https://codeberg.org/river/river) - A dynamic tiling Wayland compositor.

### GUI

* [Capy](https://github.com/capy-ui/capy) ⭐ 2,719 | 🐛 25 | 🌐 Zig | 📅 2025-12-25 - Build one codebase and get native UI on Windows, Linux and Web. [capy-ui.org](https://capy-ui.org/).
* [david-vanderson/dvui](https://github.com/david-vanderson/dvui) ⭐ 1,773 | 🐛 99 | 🌐 Zig | 📅 2026-11-29 - Easy to Integrate Immediate Mode GUI for Zig.
* [webui-dev/zig-webui](https://github.com/webui-dev/zig-webui) ⭐ 846 | 🐛 7 | 🌐 Zig | 📅 2026-11-14 - Use any web browser or WebView as GUI, with your preferred language in the backend and HTML5 in the frontend, all in a lightweight portable lib.
* [meszmate/zigzag](https://github.com/meszmate/zigzag) ⭐ 593 | 🐛 8 | 🌐 Zig | 📅 2026-10-13 - The TUI Framework for Zig.
* [rcalixte/libqt6zig](https://github.com/rcalixte/libqt6zig) ⭐ 283 | 🐛 0 | 🌐 Zig | 📅 2026-11-19 - Qt 6 for Zig.
* [kassane/qml\_zig](https://github.com/kassane/qml_zig) ⚠️ Archived - QML bindings for the Zig programming language.
* [ziglibs/positron](https://github.com/ziglibs/positron) ⭐ 124 | 🐛 2 | 🌐 C++ | 📅 2024-07-20 - A web renderer frontend for Zig applications.
* [batiati/IUPforZig](https://github.com/batiati/IUPforZig) ⚠️ Archived - IUP (Portable User Interface Toolkit) bindings for the Zig language.
* [Aransentin/ZWL](https://github.com/Aransentin/ZWL) ⭐ 107 | 🐛 5 | 🌐 Zig | 📅 2022-06-13 - A Zig Windowing Library.
* [MoAlyousef/zfltk](https://github.com/MoAlyousef/zfltk) ⭐ 85 | 🐛 8 | 🌐 Zig | 📅 2025-09-23 - Zig bindings for the FLTK gui library.
* [kotsutsumi/zylix](https://github.com/kotsutsumi/zylix) ⭐ 78 | 🐛 8 | 🌐 Zig | 📅 2026-03-15 - Zig powered cross-platform UI framework with Virtual DOM.
* [donpdonp/zootdeck](https://github.com/donpdonp/zootdeck) ⭐ 46 | 🐛 0 | 🌐 Zig | 📅 2026-04-15 - Fediverse GTK Desktop Reader. [donpdonp.github.io/zootdeck/](https://donpdonp.github.io/zootdeck/).
* [JonathanRiche/verde](https://github.com/JonathanRiche/verde) ⭐ 37 | 🐛 28 | 🌐 Zig | 📅 2026-11-23 - Native multi-agent coding desktop workspace. Use with Claude Code, Codex, Cursor, Grok and OpenCode. AI-generated.
* [lupyuen/pinephone-lvgl-zig](https://github.com/lupyuen/pinephone-lvgl-zig) ⭐ 28 | 🐛 1 | 🌐 Zig | 📅 2023-08-10 - LVGL for PinePhone (and WebAssembly) with Zig and Apache NuttX RTOS. [lupyuen.github.io/articles/lvgl2](https://lupyuen.github.io/articles/lvgl2).
* [star-tek-mb/zig-tray](https://github.com/star-tek-mb/zig-tray) ⭐ 24 | 🐛 4 | 🌐 Zig | 📅 2024-12-30 - Create tray applications with Zig.
* [lupyuen/zig-lvgl-nuttx](https://github.com/lupyuen/zig-lvgl-nuttx) ⭐ 17 | 🐛 0 | 🌐 Zig | 📅 2022-07-12 - Zig LVGL Touchscreen App on Apache NuttX RTOS.
* [happystraw/zig-webview](https://github.com/happystraw/zig-webview) ⭐ 12 | 🐛 0 | 🌐 Zig | 📅 2026-10-08 - Zig bindings for webview/webview, a tiny cross-platform library for building desktop applications with web technologies using a native browser widget.
* [zig-nostr/plaza](https://github.com/zig-nostr/plaza) ⭐ 9 | 🐛 39 | 🌐 Zig | 📅 2026-10-14 - A Nostr client for macOS and Linux on the Native SDK: a hand-written feed view drawn by the toolkit, no WebView, rendered from an in-process LMDB store. AI-assisted.
* [guanchzhou/c3s](https://github.com/guanchzhou/c3s) ⭐ 1 | 🐛 1 | 🌐 Zig | 📅 2026-11-30 - Kubernetes terminal interface written in Zig. AI-assisted.
* [pparaxan/quark](https://codeberg.org/pparaxan/quark) - Vulkan-based GUI toolkit focused on simplicity.

### Game Development

* [Mach](https://github.com/hexops/mach) ⭐ 4,868 | 🐛 165 | 🌐 Zig | 📅 2026-05-23 - A game engine & graphics toolkit for the future. machengine.org.
* [PixelGuys/Cubyz](https://github.com/PixelGuys/Cubyz) ⭐ 3,775 | 🐛 957 | 🌐 Zig | 📅 2026-11-30 - Voxel sandbox game with a large render distance, procedurally generated content and some cool graphical effects.
* [zig-gamedev/zig-gamedev](https://github.com/zig-gamedev/zig-gamedev) ⭐ 2,884 | 🐛 37 | 🌐 Zig | 📅 2026-10-25 - Building game development ecosystem for @ziglang.
* [andrewrk/tetris](https://github.com/andrewrk/tetris) ⭐ 495 | 🐛 1 | 🌐 Zig | 📅 2026-05-29 - A simple tetris clone written in Zig programming language. [www.youtube.com/watch?v=AiintPutWrE](https://www.youtube.com/watch?v=AiintPutWrE).
* [wendigojaeger/ZigGBA](https://github.com/wendigojaeger/ZigGBA) ⭐ 390 | 🐛 7 | 🌐 Zig | 📅 2025-07-19 - Work in progress SDK for creating Game Boy Advance games using Zig programming language.
* [Jack-Ji/jok](https://github.com/Jack-Ji/jok) ⚠️ Archived - A minimal 2d/3d game framework for Zig.
* [foxnne/aftersun](https://github.com/foxnne/aftersun) ⭐ 309 | 🐛 3 | 🌐 Zig | 📅 2024-06-10 - Top-down 2D RPG.
* [godot-zig/godot-zig](https://github.com/godot-zig/godot-zig) ⭐ 304 | 🐛 18 | 🌐 Zig | 📅 2024-12-29 - Zig bindings for Godot 4.
* [andrewrk/clashos](https://github.com/andrewrk/clashos) ⭐ 246 | 🐛 0 | 🌐 Zig | 📅 2020-01-26 - Multiplayer arcade game for bare metal Raspberry Pi 3 B+.
* [zPSP-Dev/Zig-PSP](https://github.com/zPSP-Dev/Zig-PSP) ⭐ 137 | 🐛 6 | 🌐 Zig | 📅 2026-10-15 - A project to bring the Zig Programming Language to the Sony PlayStation Portable.
* [prime31/zig-gamekit](https://github.com/prime31/zig-gamekit) ⭐ 131 | 🐛 3 | 🌐 Zig | 📅 2023-04-28 - Companion repo for Zig-renderkit for making 2D games.
* [DanB91/Zig-Playdate-Template](https://github.com/DanB91/Zig-Playdate-Template) ⭐ 125 | 🐛 2 | 🌐 Zig | 📅 2026-10-22 - Starter code for a Playdate program written in Zig.
* [thejoshwolfe/legend-of-swarkland](https://github.com/thejoshwolfe/legend-of-swarkland) ⭐ 107 | 🐛 5 | 🌐 Zig | 📅 2025-08-20 - Turn-based action fantasy puzzle game inspired by NetHack and Crypt of the Necrodancer. [wolfesoftware.com/legend-of-swarkland/](https://wolfesoftware.com/legend-of-swarkland/).
* [TM35-Metronome/metronome](https://github.com/TM35-Metronome/metronome) ⭐ 55 | 🐛 23 | 🌐 Zig | 📅 2025-03-07 - A set of tools for modifying and randomizing Pokémon games. [tm35-metronome.github.io/](https://tm35-metronome.github.io/).
* [MasterQ32/Ziguana-Game-System](https://github.com/MasterQ32/Ziguana-Game-System) ⭐ 54 | 🐛 1 | 🌐 Zig | 📅 2021-02-15 - A retro-style gaming console running on bare x86 metal written in Zig.
* [Avokadoen/ecez](https://github.com/Avokadoen/ecez) ⚠️ Archived - An archetype based ECS library written in pure Zig.
* [ringtailsoftware/zigtris](https://github.com/ringtailsoftware/zigtris) ⭐ 32 | 🐛 0 | 🌐 Zig | 📅 2025-12-17 - Zigtris, a terminal tetris.
* [emekoi/ziglet](https://github.com/emekoi/ziglet) ⭐ 29 | 🐛 0 | 🌐 Zig | 📅 2020-05-06 - A small Zig game library.
* [captkirk88/zevy-ecs](https://github.com/captkirk88/zevy-ecs) ⚠️ Archived - ECS similar to rust Bevy supporting very similar systems params support + more.
* [Akuli/curses-minesweeper](https://github.com/Akuli/curses-minesweeper) ⭐ 20 | 🐛 0 | 🌐 Zig | 📅 2025-02-20 - Minesweeper game written in curses with Zig.
* [zkburke/quanta](https://github.com/zkburke/quanta) ⚠️ Archived - A game engine/framework written in and for Zig.
* [fabioarnold/snake-zig](https://github.com/fabioarnold/snake-zig) ⭐ 18 | 🐛 0 | 🌐 C | 📅 2023-10-22 - A simple snake game written in the Zig programming language using OpenGL 2.
* [ryupold/zecsi](https://github.com/ryupold/zecsi) ⭐ 16 | 🐛 0 | 🌐 Zig | 📅 2023-12-19 - Small game framework made with Zig utilizing the awesome raylib.
* [ringtailsoftware/zoridor](https://github.com/ringtailsoftware/zoridor) ⭐ 16 | 🐛 0 | 🌐 Zig | 📅 2025-01-17 - Zoridor, a Quoridor game for terminal and web with a machine opponent.
* [deckarep/dungeon-rush](https://github.com/deckarep/dungeon-rush) ⭐ 13 | 🐛 0 | 🌐 Zig | 📅 2024-11-12 - An SDL snake style game ported to Zig. Originally written in C.
* [4imothy/termy48](https://github.com/4imothy/termy48) ⭐ 12 | 🐛 0 | 🌐 Zig | 📅 2023-12-13 - A 2048 game to run in terminal.
* [TM35-Metronome/tm35-nds](https://github.com/TM35-Metronome/tm35-nds) ⭐ 11 | 🐛 0 | 🌐 Zig | 📅 2019-08-09 - A library for working with Nintendo DS roms.
* [six519/YieArKUNGFUZig](https://github.com/six519/YieArKUNGFUZig) ⭐ 10 | 🐛 0 | 🌐 Zig | 📅 2025-03-20 - A Yie Ar Kung-Fu clone created in Zig with raylib.
* [Srekel/zag](https://github.com/Srekel/zag) ⭐ 9 | 🐛 0 | 🌐 Zig | 📅 2019-12-21 - Game dev project written in Zig and C.
* [kristianhasselknippe/zig-game-engine](https://github.com/kristianhasselknippe/zig-game-engine) ⭐ 9 | 🐛 0 | 🌐 C | 📅 2021-03-06 - Learning Zig through game engine.
* [deckarep/CosmicInvaders](https://github.com/deckarep/CosmicInvaders) ⭐ 8 | 🐛 0 | 🌐 C | 📅 2026-05-07 - A pixel-art Space Invaders + Tower Defense game written in Zig with raylib.
* [nitanmarcel/ScriptHookVZig](https://github.com/nitanmarcel/ScriptHookVZig) ⭐ 7 | 🐛 0 | 🌐 Zig | 📅 2024-06-15 - Library to write GTA V mods in Zig.
* [tiehuis/zstack](https://github.com/tiehuis/zstack) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2019-06-17 - Line-race tetris mode in Zig.
* [captkirk88/zevy-raylib](https://github.com/captkirk88/zevy-raylib) ⚠️ Archived - Framework for building games in Zig using raylib-zig and zevy-ecs.
* [Avokadoen/ecez\_vulkan](https://github.com/Avokadoen/ecez_vulkan) ⭐ 4 | 🐛 52 | 🌐 Zig | 📅 2024-08-20 - A scene editor built on [ecez](https://github.com/Avokadoen/ecez) ⚠️ Archived and Vulkan.
* [star-tek-mb/Paradise](https://github.com/star-tek-mb/Paradise) ⭐ 3 | 🐛 0 | 🌐 Zig | 📅 2023-03-28 - Paradise is a WebAssembly first game engine written in Zig.
* [ringtailsoftware/zero-jetpack](https://github.com/ringtailsoftware/zero-jetpack) ⭐ 3 | 🐛 0 | 🌐 C | 📅 2025-01-09 - Zero-Jetpack a web game about Ziguanas carrying eggs.
* [ajTronic/zetr](https://github.com/ajTronic/zetr) ⭐ 2 | 🐛 0 | 🌐 Zig | 📅 2025-08-20 - An aesthetic tetris clone for the terminal written in Zig.
* [Stenodyon/blink](https://github.com/Stenodyon/blink) - A game about building logic with lasers.
* [darltrash/zcutenet](https://codeberg.org/darltrash/zcutenet) - A cute\_net.h binding and wrapper for Zig, for realtime networking.
* [GasInfinity/zitrus](https://codeberg.org/GasInfinity/zitrus) - A 3DS SDK with all the bells and whistles in pure Zig.
* [MASS4/MEGA4/Turian](https://gitlab.com/mass4org/mega4/turian) - A component-based 3D game engine + editor built entirely in Zig with a Unity-style workflow.

### Audio Processing

* [orhun/linuxwave](https://github.com/orhun/linuxwave) ⭐ 667 | 🐛 16 | 🌐 Zig | 📅 2026-10-23 - Generate music from the entropy of Linux 🐧🎵. [orhun.dev/linuxwave/](https://orhun.dev/linuxwave/).
* [Hejsil/zig-midi](https://github.com/Hejsil/zig-midi) ⚠️ Archived - Zig-midi.
* [hexops/mach-sysaudio](https://github.com/hexops/mach-sysaudio) ⭐ 33 | 🐛 0 | 🌐 Zig | 📅 2024-03-06 - Cross-platform low-level audio IO in Zig.

### Image and Video Processing

* [dmtrKovalenko/odiff](https://github.com/dmtrKovalenko/odiff) ⭐ 3,306 | 🐛 20 | 🌐 Zig | 📅 2026-10-13 - ODiff - A very fast SIMD-first image comparison library (with Node.js API).
* [zigimg/zigimg](https://github.com/zigimg/zigimg) ⭐ 862 | 🐛 48 | 🌐 Zig | 📅 2026-11-27 - Zig library for reading and writing different image formats.
* [freref/fancy-cat](https://github.com/freref/fancy-cat) ⭐ 591 | 🐛 22 | 🌐 Zig | 📅 2026-08-03 - PDF reader inside the terminal.
* [bfactory-ai/zignal](https://github.com/bfactory-ai/zignal) ⭐ 486 | 🐛 0 | 🌐 Zig | 📅 2026-11-29 - Image processing library in Zig, heavily inspired by dlib.
* [ryoppippi/zigcv](https://github.com/ryoppippi/zigcv) ⭐ 162 | 🐛 21 | 🌐 Zig | 📅 2026-11-15 - Opencv bindings for Zig.
* [kassane/libvlc-zig](https://github.com/kassane/libvlc-zig) ⭐ 21 | 🐛 7 | 🌐 Zig | 📅 2023-09-03 - Zig bindings for libVLC media framework.
* [marler8997/image-viewer](https://github.com/marler8997/image-viewer) ⭐ 10 | 🐛 2 | 🌐 Zig | 📅 2025-05-04 - An image-viewer experiment written in Zig.
* [foxnne/pixi](https://github.com/foxnne/pixi) ⭐ 1 | 🐛 0 | 📅 2026-06-01 - Pixel art and animation editor written in Zig.
* [brian-sinquin/mimg](https://github.com/brian-sinquin/mimg) ⭐ 0 | 🐛 1 | 🌐 Zig | 📅 2026-01-03 - A chained-modifiers Image processing Command-line tool.

## Interoperability

### FFI Bindings

Zig wrappers and bindings for existing C/C++ libraries, providing idiomatic Zig APIs.

* [fulcrum-so/ziggy-pydust](https://github.com/fulcrum-so/ziggy-pydust) ⭐ 799 | 🐛 47 | 🌐 Zig | 📅 2026-11-20 - A toolkit for building Python extensions in Zig. [pydust.fulcrum.so/](https://pydust.fulcrum.so/).
* [floooh/sokol-zig](https://github.com/floooh/sokol-zig) ⭐ 743 | 🐛 13 | 🌐 C | 📅 2026-11-21 - Zig bindings for the sokol headers.
* [natecraddock/ziglua](https://github.com/natecraddock/ziglua) ⭐ 553 | 🐛 6 | 🌐 Zig | 📅 2026-11-06 - Zig bindings for the Lua C API.
* [mitchellh/zig-objc](https://github.com/mitchellh/zig-objc) ⭐ 362 | 🐛 2 | 🌐 Zig | 📅 2026-10-20 - Objective-C runtime bindings for Zig (Zig calling ObjC).
* [jiacai2050/zig-curl](https://github.com/jiacai2050/zig-curl) ⭐ 159 | 🐛 3 | 🌐 Zig | 📅 2026-11-02 - Zig bindings for libcurl.
* [lassade/c2z](https://github.com/lassade/c2z) ⭐ 127 | 🐛 9 | 🌐 C++ | 📅 2025-04-06 - C++ to Zig bindings and transpiler.
* [sackosoft/zig-luajit](https://github.com/sackosoft/zig-luajit) ⭐ 90 | 🐛 2 | 🌐 Zig | 📅 2026-10-19 - Zig bindings for the LuaJIT C API.
* [katafrakt/zig-ruby](https://github.com/katafrakt/zig-ruby) ⭐ 78 | 🐛 0 | 🌐 Zig | 📅 2025-11-12 - This repo contains an experiment of building a Ruby extension with Zig programming language. It implements a slightly altered version of 100 doors from Rosetta Code.
* [arshidkv12/zig-php](https://github.com/arshidkv12/zig-php) ⭐ 25 | 🐛 0 | 🌐 Zig | 📅 2025-09-14 - Write PHP extension in Zig.
* [ExpidusOS/zig-flutter](https://github.com/ExpidusOS/zig-flutter) ⚠️ Archived - Flutter with Zig.
* [happystraw/phpz](https://github.com/happystraw/phpz) ⭐ 8 | 🐛 3 | 🌐 Zig | 📅 2026-11-30 - Build PHP extensions with Zig.
* [jiacai2050/zig-rocksdb](https://github.com/jiacai2050/zig-rocksdb) ⭐ 6 | 🐛 1 | 🌐 Zig | 📅 2025-09-21 - Zig bindings for RocksDB.
* [OnlyF0uR/pqc-zig](https://github.com/OnlyF0uR/pqc-zig) ⭐ 5 | 🐛 0 | 🌐 Zig | 📅 2025-05-01 - Zig bindings and abstractions for [PQClean](https://github.com/PQClean/PQClean/) ⚠️ Archived, post-quantum cryptography.
* [jiacai2050/zig-jemalloc](https://github.com/jiacai2050/zig-jemalloc) ⭐ 4 | 🐛 0 | 🌐 C | 📅 2024-10-27 - Zig allocator baked by jemalloc.
* [pedronaugusto/zjolt](https://github.com/pedronaugusto/zjolt) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2026-09-14 - Zig bindings for Jolt Physics — the whole runtime, from shapes and the step to constraints, characters, vehicles, ragdolls, soft bodies and hair. AI-assisted.
* [pedronaugusto/zecs](https://github.com/pedronaugusto/zecs) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2026-10-31 - Zig bindings for flecs, Sander Mertens's entity component system — vendored byte for byte. AI-assisted.
* [pedronaugusto/ztypeset](https://github.com/pedronaugusto/ztypeset) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2026-11-14 - Text shaping and glyph rasterisation for Zig: vendored FreeType, HarfBuzz, SheenBidi and libunibreak behind one package. AI-assisted.
* [pedronaugusto/zozz](https://github.com/pedronaugusto/zozz) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-10-31 - Zig bindings for the ozz-animation runtime — skeletal animation sampling. AI-assisted.
* [pedronaugusto/zmeshopt](https://github.com/pedronaugusto/zmeshopt) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-10-25 - Zig bindings for meshoptimizer — mesh indexing, optimization, simplification, compression and meshlet building. AI-assisted.
* [pedronaugusto/zcgltf](https://github.com/pedronaugusto/zcgltf) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2026-10-31 - Zig bindings for cgltf — glTF 2.0 parsing, validation, accessor reading and writing. AI-assisted.
* [pedronaugusto/zrecast](https://github.com/pedronaugusto/zrecast) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-10-31 - Zig bindings for recastnavigation — navmesh baking, path queries, off-mesh links, dynamic obstacles through a tile cache and crowd steering. AI-assisted.

### Build with Zig

Existing C/C++ projects that have replaced their original build systems with Zig's build system, enabling seamless cross-compilation and dependency management via `zig build`.

* [raylib](https://github.com/raysan5/raylib/) ⭐ 35,845 | 🐛 8 | 🌐 C | 📅 2026-11-30 - A simple and easy-to-use library to enjoy videogames programming.
* [libxlsxwriter](https://github.com/jmcnamara/libxlsxwriter) ⭐ 1,767 | 🐛 15 | 🌐 C | 📅 2026-11-25 - A C library for creating Excel XLSX files, build system replaced by Zig.
* [FFmpeg](https://github.com/andrewrk/ffmpeg) ⭐ 331 | 🐛 9 | 🌐 C | 📅 2026-10-30 - Library FFmpeg with the build system replaced by Zig.
* [openssl](https://github.com/kassane/openssl-zig) ⭐ 30 | 🐛 0 | 🌐 C | 📅 2026-04-20 - TLS/SSL and crypto library (uses Zig Build).
* [pulseaudio](https://github.com/andrewrk/pulseaudio) ⭐ 28 | 🐛 0 | 🌐 C | 📅 2026-07-03 - Library pulseaudio with the build system replaced by Zig.
* [libz](https://github.com/andrewrk/libz) ⭐ 15 | 🐛 3 | 🌐 C | 📅 2024-04-17 - Library zlib with the build system replaced by Zig.
* [libchromaprint](https://github.com/andrewrk/libchromaprint) ⭐ 14 | 🐛 0 | 🌐 C++ | 📅 2024-02-25 - Library chromaprint with the build system replaced by Zig.
* [boring\_tls](https://github.com/Thomvanoorschot/boring_tls) ⭐ 11 | 🐛 1 | 🌐 Zig | 📅 2026-01-15 - Google's BoringTLS client and server. Adds TLS to any (including non standard library) TCP/HTTP traffic.
* [wolfssl](https://github.com/kassane/wolfssl) ⭐ 10 | 🐛 1 | 🌐 C | 📅 2026-02-25 - Library WolfSSL Using Zig Build.
* [asio](https://github.com/kassane/asio) ⭐ 8 | 🐛 0 | 🌐 C++ | 📅 2026-03-25 - The Asio C++ Library with Zig build-system.
* [libmp3lame](https://github.com/andrewrk/libmp3lame) ⭐ 7 | 🐛 2 | 🌐 C | 📅 2026-08-02 - Library libmp3lame with the build system replaced by Zig.
* [Standalone](https://github.com/kassane/Standalone-Server) ⭐ 5 | 🐛 0 | 🌐 C++ | 📅 2025-03-10 - An Asio standalone C++ HTTP/S Server (uses Zig build-system).
* [libvorbis](https://github.com/andrewrk/libvorbis) ⭐ 3 | 🐛 0 | 🌐 C | 📅 2026-03-31 - Library libvorbis with the build system replaced by Zig.
* [libogg](https://github.com/andrewrk/libogg) ⭐ 3 | 🐛 0 | 🌐 C | 📅 2026-03-31 - Library libogg with the build system replaced by Zig.
* [json](https://github.com/kassane/json) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2024-08-04 - Library JSON for Modern C++ (uses Zig build-system).
* [fiber](https://github.com/kassane/fiber) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2024-09-04 - Userland threads using Zig build.
* [hana](https://github.com/kassane/hana) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2024-08-04 - Your standard library for metaprogramming.
* [fmt](https://github.com/kassane/fmt) ⭐ 1 | 🐛 1 | 🌐 C++ | 📅 2024-09-28 - A modern formatting library (uses Zig build-system).
* [boost async](https://github.com/kassane/cobalt) ⭐ 1 | 🐛 0 | 🌐 C++ | 📅 2024-06-26 - Coroutines for C++20 & asio (uses Zig build for testing).
* [outcome](https://github.com/kassane/outcome) ⭐ 1 | 🐛 0 | 🌐 C++ | 📅 2024-08-04 - Provides very lightweight `outcome<T>` and `result<T>` (non-Boost edition) (uses Zig build-system).
* [cppfront](https://github.com/kassane/cppfront-zigbuild) ⭐ 1 | 🐛 1 | 🌐 Zig | 📅 2025-11-21 - Build Cppfront with Zig build.
* [libui-ng](https://github.com/happystraw/libui-ng) ⭐ 1 | 🐛 0 | 🌐 C | 📅 2026-02-11 - Library libui-ng (a portable GUI library for C) with the build system replaced by Zig.
* [libebur128](https://github.com/andrewrk/libebur128) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2023-12-05 - Library libebur128 with the build system replaced by Zig.
* [boost unordered](https://github.com/kassane/unordered) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2024-06-27 - Boost.org unordered module (uses Zig build).
* [context](https://github.com/kassane/context) ⭐ 0 | 🐛 0 | 🌐 Assembly | 📅 2024-06-26 - Library `boost.context` using Zig build.
* [observable](https://github.com/kassane/observable_unique_ptr) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2023-07-13 - Unique-ownership smart pointers with observable lifetime.
* [Catch2](https://github.com/kassane/Catch2) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2023-10-05 - A modern, C++-native, test framework for unit-tests, TDD and BDD - using C++14, C++17 and later (C++11 support is in v2.x branch, and C++03 on the Catch1.x branch) - uses Zig build-system.
* [intrusive](https://github.com/kassane/intrusive) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2023-06-19 - Boost.org intrusive module.
* [range](https://github.com/kassane/range-v3) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2024-08-04 - The Range library for C++14/17/20, basis for C++20's std::ranges.
* [benchmark](https://github.com/kassane/benchmark) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2024-02-17 - A microbenchmark support library. First posted on [Ziggit](https://ziggit.dev/t/is-there-a-list-of-projects-that-has-been-zigged/1785).
* [nasm](https://github.com/andrewrk/nasm) - Library nasm with the build system replaced by Zig.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-11-30._
