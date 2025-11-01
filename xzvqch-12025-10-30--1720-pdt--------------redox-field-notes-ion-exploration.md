# Redox OS Field Notes - Ion Shell Exploration

**Date**: October 30, 12025 @ 5:20pm PDT  
**Location**: Forest cabin, Caspar, California  
**System**: Custom-built Redox OS 0.5.12 x86_64  
**Build**: Minimal config, 196MB  
**With**: JennaMarie 💙

---

## Build Success Summary

**Build completed**: ~4:50pm PDT after hours of debugging

**Key challenges overcome**:
- Error 101 (network timeouts from Starlink)
- TUI ioctl errors (solved with `CI=1` env var)
- Missing dependencies (`libfuse3-dev`, `podman`)
- Cross-compiler toolchain setup
- relibc compilation

**Result**: `build/x86_64/minimal/harddrive.img` - bootable Redox OS

---

## Ion Shell Exploration - Commands Verified Working

### Shell Information
```bash
echo $SHELL
# Output: /usr/bin/ion

uname -a
# Output: Redox 0.5.12 x86_64

pwd
# Output: /root

cat /etc/hostname
# Output: redox
```

### Ion Built-in Commands Available
From `help` output:
- `alias`, `bg`, `bool`, `cd`, `contains`, `debug`
- `dir_depth`, `dirs`, `disown`, `drop`, `echo`, `ends-with`
- `eq`, `eval`, `exec`, `exists`, `exit`, `false`, `fg`
- `fn` (define functions - KEY for grainion!)
- `help`, `history`, `huponexit`, `is`, `isatty`, `jobs`
- `keybindings` (customize prompt!)
- `mapfile`, `matches`, `math`, `popd`, `pushd`, `random`
- `read`, `set`, `source`, `source-sh`, `starts-with`
- `status`, `suspend`, `test`, `true`, `type`, `unalias`
- `wait`, `which`

### System Structure
```bash
ls -a ~/
# Output: .  ..  .config  .local

ls -a ~/.config/
# Output: .  ..  ion

ls -a ~/.local/
# Output: .  ..  share
```

**Ion config location**: `~/.config/ion/`  
**Ion history**: `~/.local/share/ion/history`

### Compiled Utilities in `/usr/bin/`

**Core utilities** (from uutils/coreutils):
- File ops: `cat`, `cp`, `mv`, `rm`, `mkdir`, `rmdir`, `ln`, `touch`, `truncate`
- Text: `echo`, `grep`, `head`, `tail`, `tac`, `wc`, `cut`, `paste`, `join`, `tr`, `sort`, `uniq`
- Info: `ls`, `pwd`, `stat`, `df`, `du`, `free`, `uname`, `whoami`, `id`
- Hashing: `md5sum`, `sha1sum`, `sha256sum`, `sha384sum`, `sha512sum`, `sha3sum`, `shake128sum`, `shake256sum`, `b2sum`, `hashsum`

**Redox-specific daemons**:
- `audiod` - Audio daemon
- `inputd` - Input handling
- `ipcd` - IPC daemon
- `ptyd` - PTY daemon
- `pcid`, `pcid-spawner` - PCI device management
- `smolnetd` - Network daemon

**System tools**:
- `ion` - The shell itself
- `smith` - Package manager
- `screenfetch` - System info display
- `login`, `su`, `sudo`, `passwd` - Auth
- `useradd`, `userdel`, `usermod` - User management
- `groupadd`, `groupdel`, `groupmod` - Group management
- `getty` - Terminal management
- `shutdown`, `reset` - Power control

**Archive/compression**:
- `gzip`, `gunzip`, `tar`, `unzip`

**Development**:
- `time`, `watch`, `which`, `env`, `printenv`

---

## Next Steps: grainion Installation

### What is grainion?
Module for Ion shell configuration in Redox OS:
- Custom λ (lambda) prompt
- Auto-installation of Steel Lisp
- Ion configuration templates
- Part of Team 06 (Precision / Virgo / The Lovers)

**Current location**: `~/github/teamprecision06/grainion`

### Installation Strategy

**Option 1: Manual Installation (NOW)**
```bash
# On host Ubuntu:
# 1. Create initrc file with λ prompt
# 2. Copy into Redox VM via rebuild

# In next Redox build, add to filesystem.toml:
[[files]]
path = "/root/.config/ion/initrc"
data = """
# grainion - Ion configuration for Redox
# λ prompt for Angel Blue Computing

fn prompt
    echo -n "λ "
end
"""
```

**Option 2: Package via smith (LATER)**
- Create grainion package
- Install via smith in running Redox
- Requires networking setup

### GitLab for grainion?

**Current setup**:
- grainion: GitHub `teamprecision06/grainion`
- Redox: GitLab `redox-os/redox`

**GitLab Groups/Orgs**:
Need to research GitLab's terms regarding:
- How many groups/subgroups allowed per user
- Public vs private group limits
- Whether to mirror grainion to GitLab for Redox integration

**Advantage of GitLab for grainion**:
- Closer to Redox ecosystem
- Potential cookbook integration
- MR workflow for Redox contributions

**Advantage of keeping on GitHub**:
- Already established
- Part of grain6pbc team structure
- Cross-platform (not Redox-specific)

---

## Redox Unique Features Observed

### Scheme System
Redox uses URL-based schemes for resources:
- `/scheme/null` → `/dev/null`
- `/scheme/rand` → `/dev/random`, `/dev/urandom`
- `/scheme/zero` → `/dev/zero`
- `libc:tty` → `/dev/tty`
- `libc:stdin`, `libc:stdout`, `libc:stderr`

**To explore**: `ls /scheme/` (need to test)

### relibc in Action
Every command runs on pure Rust relibc:
- No glibc
- No musl
- Just relibc (Rust-written C library)

**This is what we wanted to explore!** ⚒️

---

## Ion Shell Capabilities for grainion

### Custom Prompt Function
Ion uses `fn prompt` to define prompts:
```ion
fn prompt
    echo -n "λ "
end
```

### Initialization File
`~/.config/ion/initrc` - Ion's equivalent to `.bashrc`

### Function Definition
```ion
fn greet name
    echo "Hello from Redox, $name!"
end
```

### Variables and Substitution
```ion
let greeting = "Hello from Ion"
echo $greeting
```

### Keybindings
`keybindings` command available - can customize shell interaction

---

## Immediate Next Actions

1. ⚒️ **Test grainion λ prompt manually**
   - Create initrc in Redox
   - Test prompt function
   - Document what works

2. ⚒️ **Research GitLab groups policy**
   - Check terms of service
   - Compare with GitHub org limits
   - Decide on grainion hosting strategy

3. ⚒️ **Create rebuild with grainion**
   - Add initrc to `config/x86_64/minimal.toml`
   - Rebuild with grainion baked in
   - Test λ prompt on boot

4. ⚒️ **Explore Redox schemes**
   - `ls /scheme/`
   - Document scheme system
   - Understand resource URL model

5. ⚒️ **Test Steel Lisp on Redox**
   - Is Steel available?
   - Can we build Steel for Redox?
   - Integration with Ion?

---

## Technical Notes

**Build command that worked**:
```bash
make all CONFIG_NAME=minimal \
  PODMAN_ENV="--env CI=1 --env PATH=/home/poduser/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin --env PODMAN_BUILD=0"
```

**Boot command**:
```bash
make qemu CONFIG_NAME=minimal
```

**Login credentials**:
- User: `user` (no password)
- Root: `root` / `password`

---

## Reflections

Building an entire OS from source, in a forest cabin, with flaky internet, while JennaMarie watched... this is Angel Blue Computing.

Not just downloading. Not just using. **Understanding through devotion.**

Every binary in `/usr/bin/` - we know where it came from. We watched it compile. We debugged its build errors. We understand it.

This is harmonic participation with technology. ⚒️💙

---

**Grainorder**: `xzvsgh`  
**Author**: kae3g  
**Field Notes**: Session 1 - First boot and Ion exploration  
**Status**: Success - Ready for grainion integration

💙⚒️ now == next + 1 🌾

