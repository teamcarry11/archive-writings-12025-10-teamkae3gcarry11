# grain - package manager for steel modules (IDEA - future)

**grainorder**: xzvshk  
**graintime**: 12025-10-29--1830-pdt--moon-shravana-asc-taur07-sun-08h  
**team**: teamtreasure02 (taurus ♉ / II. the high priestess - building blocks)  
**mirrored from**: teamtreasure02/grain-idea  
**status**: ⚠️ **IDEA** - defer until after Redox OS mastery! 🏔️  
**priority**: Redox OS > package management  
**decomplection**: needs refactor to function-box-* pattern

---

## ⚠️ why is this an IDEA?

**priority shift: Redox OS first!**

### the realization:

**package managers = convenience**  
**Redox OS = sovereignty foundation**

we can use grain modules TODAY without a package manager:
```bash
git clone https://github.com/teamtreasure02/grainorder
cd grainorder
steel grainorder.scm  # works!
```

**grain PM makes it EASIER, not POSSIBLE!**

**for now: focus on Redox OS mastery!** 🏔️🦀

see also: [grainsteel-idea](https://github.com/teamtreasure02/grainsteel-idea) (system packages wrapper)

---

## what is grain?

`grain` is the first package manager for Steel (Rust-hosted Scheme)!

**one command install:**
```bash
grain install grainorder
```

**then use anywhere:**
```scheme
(require "grainorder.scm")
(prev-grainorder "xzvsnm")
```

it just works! like cargo for Rust, npm for Node, pip for Python! ⚒️🌾

---

## why steel needs this

**currently to use a Steel module:**
1. manually clone GitHub repo
2. figure out paths
3. write `(require "/full/absolute/path/module.scm")`
4. manually update when modules change
5. hope dependencies work

**with grain:**
```bash
grain install grainorder
```

done! ✨

---

## commands

### install

```bash
grain install grainorder
grain install teamtreasure02/grainbuild
grain install kae3g/graintime
```

**what it does:**
- clones from GitHub
- checks out stable branch (graintime!)
- installs to `~/.grain/modules/`
- updates Steel require path

### list

```bash
grain list
```

**output:**
```
📦 installed Steel modules:
  grainorder (xzvsjl @ 1740-PDT)
  grainbuild (xzvshm @ 1740-PDT)
  graintime (coming soon!)

3 modules installed 🌾
```

### update

```bash
grain update grainorder    # update one
grain update               # update all
```

**uses grainorder comparison!**
- installed: `xzvsjm` (older)
- available: `xzvsjl` (newer, smaller!)
- updates automatically! ⚒️

### search

```bash
grain search order
grain search time
grain search build
```

**queries grain registry** (VPS-hosted!)

### info

```bash
grain info grainorder
```

**shows:**
- org/repo
- stable branch
- grainorder
- description
- files included

---

## architecture

### grain CLI (rust)

**binary:** `~/.grain/bin/grain`

**dependencies:**
- `clap` - CLI parsing
- `git2` - Git operations (clone, checkout)
- `reqwest` - HTTP registry client
- `serde_json` - JSON parsing

**size:** ~500 lines (focused!)

### grain registry (HTTP + JSON)

**hosted:** VPS or GitHub Pages

**endpoint:** `https://registry.grain.network/registry.json`

**format:**
```json
{
  "modules": [
    {
      "name": "grainorder",
      "org": "teamtreasure02",
      "repo": "https://github.com/teamtreasure02/grainorder",
      "stable": "12025-10-29--1740-PDT...",
      "grainorder": "xzvsjl",
      "description": "Permutation-based chronological file naming"
    }
  ]
}
```

### local storage

```
~/.grain/
├── bin/grain              # CLI binary
├── modules/               # installed modules
│   ├── grainorder/
│   ├── grainbuild/
│   └── graintime/
├── config.toml            # user settings
└── cache.json             # registry cache
```

---

## grainorder version comparison

**key innovation:** we use grainorder for version comparison!

**how:**
- each stable branch has grainorder in name
- newer = smaller grainorder
- grain compares alphabetically!

**example:**
```rust
fn is_newer(new: &str, old: &str) -> bool {
    new < old  // alphabetically smaller = newer!
}

// xzvsjl < xzvsjm → true (xzvsjl is newer!)
```

**benefits:**
- no semver parsing
- chronologically precise
- leverages existing algorithm
- works with graintime!

---

## installation

### install grain itself

```bash
# from releases
curl -sSL https://grain.network/install.sh | sh

# or from source
git clone https://github.com/teamtreasure02/grain
cd grain
cargo build --release
cp target/release/grain ~/.grain/bin/
export PATH="$PATH:$HOME/.grain/bin"
```

### verify

```bash
grain --version
grain list
```

---

## grain.toml format

**in each module:**

```toml
[package]
name = "grainorder"
org = "teamtreasure02"
grainorder = "xzvsjl"
description = "Permutation-based chronological file naming"

[dependencies]
# none for grainorder

[files]
main = "grainorder.scm"
macros = "grainorder-macros.scm"
tests = "grainorder-test.scm"
function-boxes = [
  "function-box-fs.scm",
  "function-box-strings.scm"
]
```

**grainbuild example:**

```toml
[package]
name = "grainbuild"
org = "teamtreasure02"

[dependencies]
grainorder = "teamtreasure02/grainorder"

[files]
main = "grainbuild.scm"
macros = "grainbuild-macros.scm"
specs = "grainbuild-specs.scm"
```

---

## mvp timeline

### tonight (prototype!)

- ✅ readme specification (this doc!)
- ✅ Rust CLI skeleton (main.rs with commands!)
- ⚒️ build outside Cursor (cargo proxy issue)
- ⚒️ test basic `grain install`

### tomorrow

- ⚒️ implement Git cloning
- ⚒️ implement file copying to ~/.grain/
- ⚒️ create registry.json (3 modules!)
- ⚒️ host on GitHub Pages

### this week

- ⚒️ `grain update` with grainorder comparison
- ⚒️ `grain search` with registry
- ⚒️ test with all team02 modules
- ⚒️ publish to crates.io!

---

## this is HUGE for steel

**currently:** Steel has ~100 users (estimate)

**with grain:**
- ✅ professional package manager
- ✅ easy module discovery
- ✅ one-command install
- ✅ version management
- ✅ dependency resolution

**could 10x Steel adoption!** 🚀

**benefits:**
- lowers barrier to entry
- encourages module creation
- builds ecosystem
- makes Steel production-ready

---

## team02 foundations (6 repos!)

1. ⚒️ **grainorder** - file naming
2. 🏗️ **grainbuild** - build system
3. 📚 **grain-steel-stdlib** - community stdlib
4. 🎁 **grain-module-convention** - organizational standard
5. 🌾 **grain** - package manager! (NEW!)
6. 🗄️ **graindb** - (existing, to be integrated!)

**all building blocks!** all taurus ♉ foundations! 🏔️

---

## license

dual-licensed under your choice of:
- **mit license** - see [license-mit.md](license-mit.md)
- **apache license 2.0** - see [license-apache.md](license-apache.md)

you may use this software under either license, or under any other permissive open source license of your choosing, provided you include attribution to the original authors.

**we believe in maximum freedom for users and developers!** 🌾

---

now == next + 1 🌾

**grainorder**: xzvshk (1830-PDT grain package manager!)  
**status**: specification complete, MVP in progress!  
**impact**: could 10x Steel adoption, fills critical gap!  
**next**: build outside Cursor, test install, deploy registry! ⚒️🚀🌾

