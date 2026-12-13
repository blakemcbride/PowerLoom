# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

PowerLoom 5.0.0 (USC ISI), a logic-based knowledge representation and reasoning system (KIF-variant language, backward-chaining inference). This copy is the original 5.0.0 distribution plus small patches to run under SBCL. `StartUp.md` is the current, accurate guide for SBCL; `README` and `README-POWERLOOM` are the original ISI docs and are partly out of date (they reference Allegro CL, `logic/doc/`, and so on).

## Commands

Run everything from the project root; the loader resolves paths from its own location.

```bash
sbcl --load load-powerloom.lisp     # compile (first run only, about 10 seconds) and load
```

Then at the SBCL prompt:

```lisp
(powerloom)                         ; enter the PL-USER |= listener; (stop) leaves it
(in-package "STELLA")               ; or drive PowerLoom directly from the Lisp REPL
```

Inside the listener:

```lisp
(run-powerloom-tests)               ; full test suite (sources/logic/demos/test-suite.plm)
(demo "equations" FALSE)            ; run one demo from sources/logic/demos/ without pausing
(demo)                              ; menu of demos
```

Java version (prebuilt jars in `native/java/lib/`, no build needed):

```bash
./powerloom --java --batch -e '(run-powerloom-tests)'
./powerloom --gui
```

Force a clean Lisp recompile by deleting `native/lisp/bin/` (git-ignored fasl cache, keyed by Lisp version).

Root `Makefile`: `make lisp` compiles under SBCL (`LISP = sbcl`), `make c++` builds `native/cpp/powerloom/powerloom` and the shared libraries in `native/cpp/lib/` (run it with `./powerloom --c++`; the binary always exits with status 1), `make clean` removes C++ objects, and `make extraclean` also deletes the fasl cache. Avoid `kill-lisp-sources`: it deletes every `.lisp` file in the tree, including `load-powerloom.lisp`. `native/java/pom.xml` is the Maven build for the Java side.

## Architecture

**Everything is written in STELLA and translated.** STELLA is a strongly typed Lisp-like language whose translator emits Common Lisp, C++ and Java. The real sources are the `.ste` files under `sources/`; `native/{lisp,cpp,java}/` hold the translator's output for each system.

- `sources/stella/` — the STELLA language itself: runtime, translators (`cl-translate*.ste`, `cpp-*.ste`, `java-*.ste`), and hand-written per-language support (`cl-lib/`, `cpp-lib/`, `javalib/`).
- `sources/logic/` — the PowerLoom reasoner (propositions, rules, query, inference, classifier, KIF reader, `pli` API). Demos and the test suite are in `sources/logic/demos/`.
- `sources/powerloom/` — top-level system that pulls in `logic` and `powerloom-extensions`.
- `sources/systems/*-system.ste` — `defsystem` files. Each lists the system's files in load order, required systems, and language-specific files. A new source file must be added here.
- Optional systems: `utilities`, `sdbc`/`rdbms` (database access), `webtools`, `ontosaurus` (web KB browser, static assets in `htdocs/`), `powerloom-server`, `powerloom-gui` (Java only).
- `kbs/` — sample knowledge bases (`.plm`). `python/` — Python bindings (`pli.py`, `ploompi.py`) and related tools.

**Lisp output comes in two flavours per file:** `.slisp` implements STELLA objects as structs (fast, the default via `*load-cl-struct-stella?*` in `load-powerloom.lisp`), `.lisp` uses CLOS (slower, tolerates class redefinition). The two must be kept in step.

**The SBCL port was made by hand-editing translated files** (`native/lisp/stella/primal.slisp`, `streams.slisp`), not the `.ste` sources. Retranslating with `translate-system` would overwrite those edits, so a fix either goes in both the `.ste` source and the translated output, or the hand patch is reapplied after translation.

**Load sequence:** `load-powerloom.lisp` loads `native/lisp/stella/load-stella.slisp` to boot STELLA, defines the `PL:` logical host, then calls `(stella::make-system "powerloom" :common-lisp ...)`, which compiles and loads each system in dependency order. Setting `*load-all-extensions?*` to `t` there also loads the optional systems.

**The `STELLA` Lisp package does not use `COMMON-LISP`.** All PowerLoom code lives in it, and CL symbols need a `CL:` prefix there (`CL:nil`, `CL:exit`). STELLA modules (`STELLA`, `LOGIC`, `PL-KERNEL`, `PL-USER`) are a separate namespace layer from Lisp packages; user knowledge bases normally go in `PL-USER` or a child module.
