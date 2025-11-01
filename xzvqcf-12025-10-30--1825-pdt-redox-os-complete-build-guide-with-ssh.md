# redox os complete build guide - angel blue computing from source

**grainorder**: xzvsdn (newest!)  
**graintime**: 12025-10-30--1825-pdt--moon-dhanistha-asc-scor30-sun-12h  
**author**: kae3g + glow g2  
**team**: team 03 (gemini ♊ / the empress - nurturing creation)  
**philosophy**: angel blue computing - understanding through devotion  
**status**: COMPLETE SUCCESS! custom redox built, booted, explored! ⚒️💙

---

## what we actually built today (real experience)

**october 30, 12025 - forest cabin, caspar, california - with jennamarie 💙**

we built a complete operating system from source, in a forest cabin with flaky starlink internet, and succeeded!

**timeline:**
- 12:15pm: started build
- 2:00pm: debugging errors (Error 101, missing deps)
- 4:50pm: BUILD COMPLETE! 
- 5:10pm: first boot
- 5:20pm: exploring ion shell
- 5:35pm: approved for redox gitlab!
- 6:25pm: writing this guide

**this is angel blue computing** - we understood redox through devotion, staying with every error until we comprehended it.

---

## prerequisites (what you need)

### your ubuntu system
- ubuntu 24.04 lts (or similar)
- 16gb+ ram recommended
- 50gb+ free disk space
- stable internet connection (or patience for retries!)

### install dependencies

```bash
# qemu for virtual machines
sudo apt install -y qemu-system-x86 qemu-kvm

# build dependencies
sudo apt install -y libfuse3-dev podman

# optional: gitlab cli (for contributing)
sudo apt install -y glab
```

**why these?**
- `qemu` - runs redox virtual machine
- `libfuse3-dev` - filesystem support for redox build tools
- `podman` - containerized build environment (redox uses this!)
- `glab` - gitlab cli (for merge requests to redox)

---

## step 1: clone redox source (10 min)

### create gitlab directory

```bash
mkdir -p ~/gitlab/redox-os
cd ~/gitlab/redox-os
```

**why `~/gitlab/`?** redox lives on gitlab.redox-os.org, so we separate it from github repos!

### clone the source

```bash
git clone https://gitlab.redox-os.org/redox-os/redox.git
cd redox
```

### fetch submodules (IMPORTANT!)

```bash
git submodule update --init --recursive
```

**this downloads:**
- cookbook (package recipes)
- relibc (rust c library)
- kernel source
- drivers
- all the things!

**time**: ~5-10 minutes depending on internet

---

## step 2: understand the configs (5 min)

### available configurations

```bash
ls config/x86_64/
```

**you'll see:**
- `minimal.toml` - smallest system (196mb) ← START HERE!
- `demo.toml` - what the demo iso uses
- `desktop.toml` - full desktop environment
- `server.toml` - server config
- and more!

### look at minimal config

```bash
cat config/x86_64/minimal.toml
```

**this shows** what packages will be included. for first build, minimal is perfect!

---

## step 3: build redox! (45-90 min)

### the key insight: CI mode

**we discovered**: the build has a TUI (terminal UI) that fails in some terminals!

**the fix**: use `CI=1` to disable the TUI

### the complete build command

```bash
make all CONFIG_NAME=minimal \
  PODMAN_ENV="--env CI=1 --env PATH=/home/poduser/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin --env PODMAN_BUILD=0"
```

**what this does:**
1. builds the installer tools
2. builds relibc (rust c library!)
3. builds the cross-compiler toolchain
4. compiles all packages (ion, kernel, coreutils, etc.)
5. creates the filesystem
6. generates `build/x86_64/minimal/harddrive.img`

### what you'll see

**first (15-20 min):**
```
Compiling redox_installer...
Compiling redoxfs...
Building podman image...
```

**then (30-60 min):**
```
cook base - successful
cook ion - successful  
cook kernel - successful
cook relibc - successful
```

**finally:**
```
Installing packages...
Creating filesystem...
mv harddrive.img.partial harddrive.img
```

### if you get errors

**Error 101 - network timeout:**
- your internet dropped during package download
- wait for stable connection
- run `make pull` then retry

**"inappropriate ioctl for device":**
- you forgot `CI=1`!
- use the full command above with PODMAN_ENV

**"fuse3 not found":**
- install libfuse3-dev: `sudo apt install libfuse3-dev`

**"podman not found":**
- install podman: `sudo apt install podman`

---

## step 4: boot your custom redox! (2 min)

### using the direct qemu command

**in an external terminal** (not cursor - so you can use cursor for other commands):

```bash
cd ~/gitlab/redox-os/redox && qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 1024 \
  -smp 2 \
  -drive file=build/x86_64/minimal/harddrive.img,format=raw \
  -device e1000,netdev=net0 \
  -netdev user,id=net0
```

**what this means:**
- `-enable-kvm` - use fast virtualization
- `-cpu host` - match your cpu
- `-m 1024` - 1gb ram (minimal!)
- `-smp 2` - 2 cpu cores
- `-drive file=...` - YOUR built image!
- `-device e1000` - network card
- `-netdev user` - user-mode networking

### or using make (simpler)

```bash
make qemu CONFIG_NAME=minimal
```

**but this might try to rebuild!** the direct qemu command is safer.

---

## step 5: login and explore! (30 min)

### login credentials

**from the build config:**
- user: `user` (no password!)
- root: `root` / password: `password`

**login as user** - they're in the `sudo` group!

### verify your system

```bash
# what shell?
echo $SHELL
# output: /usr/bin/ion

# what os?
uname -a
# output: Redox 0.5.12 x86_64

# where am i?
pwd
# output: /home/user

# what's my hostname?
cat /etc/hostname
# output: redox
```

### explore ion shell

```bash
# see all builtins
help

# output shows:
# fn, keybindings, source, eval, test, math, etc.
```

### check compiled utilities

```bash
ls /usr/bin/
```

**you built ALL of these:**
- ion (shell)
- sudo, useradd, passwd (user management)
- ls, cat, grep, etc. (coreutils from uutils!)
- sha256sum, blake2, etc. (hashing tools)
- smith (redox package manager!)
- screenfetch (show off your os!)

### verify user permissions

```bash
cat /etc/passwd
# shows: root and user accounts

cat /etc/group  
# shows: sudo group with user as member!
```

---

## what we learned (real insights from building)

### relibc is amazing

redox uses **relibc** - a c library written entirely in rust!

**not glibc. not musl. relibc!**

this means:
- memory safety in the c library itself
- no gcc dependency (eventually)
- pure rust from kernel to userspace

### ion shell is powerful

**built-in features we verified:**
- `fn` - define custom functions!
- `keybindings` - customize your shell
- `source` - load config files
- `eval`, `test`, `math` - scripting power

**config location:** `~/.config/ion/initrc`

### redox scheme system is unique

traditional unix:
```
/dev/null  - device file
```

redox:
```
/scheme/null  - url-based resource!
/dev/null → /scheme/null (symlink)

also:
libc:stdin, libc:stdout, libc:stderr
```

**everything is a url!** this is radical and beautiful.

---

## next: adding ssh access

### why ssh?

**copy/paste in qemu is hard!** ssh solves this:
- paste grainion config easily
- copy files from ubuntu to redox
- develop remotely
- scp for file transfer

### the plan

**1. add ssh to build config**

edit `config/x86_64/minimal.toml`:
```toml
[packages]
# ... existing packages ...
# FUTURE: add ssh package when available
```

**2. add your public key to build**

generate key on ubuntu:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/redox_ed25519
```

add to build config for auto-authorization!

**3. rebuild with ssh**

```bash
make all CONFIG_NAME=minimal \
  PODMAN_ENV="--env CI=1 ..."
```

**4. boot with port forwarding**

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 1024 \
  -smp 2 \
  -drive file=build/x86_64/minimal/harddrive.img,format=raw \
  -device e1000,netdev=net0 \
  -netdev user,id=net0,hostfwd=tcp::2222-:22
```

**5. ssh in!**

```bash
ssh -p 2222 user@localhost
```

**then we can paste grainion, copy steel code, everything!**

---

## next: installing grainion (ion config)

### what is grainion?

module from team 06 (precision / virgo / the lovers) that configures ion shell:
- custom λ (lambda) prompt
- ion configuration
- steel integration (future)

**repo**: https://github.com/teamprecision06/grainion

### manual installation (if no ssh)

in redox terminal, type carefully:

```ion
mkdir -p ~/.config/ion

fn prompt
    echo -n "λ "
end
```

press enter a few times - see the λ prompt!

### make it permanent

```ion
echo 'fn prompt
    echo -n "λ "
end' > ~/.config/ion/initrc

# reload config
source ~/.config/ion/initrc
```

### via ssh (easier!)

once ssh works:

```bash
# on ubuntu:
scp -P 2222 grainion/template/initrc user@localhost:~/.config/ion/
```

done!

---

## next: contributing to redox

### gitlab access

**you need approval!** join their matrix chat:
https://matrix.to/#/#redox-join:matrix.org

**tell them:**
- you built redox from source
- you want to contribute (ssh support, etc.)
- your gitlab username

**they'll approve you** (ribbon approved me in ~30 min!)

### submitting merge requests

once approved:

```bash
# fork redox on gitlab
# clone your fork
git clone https://gitlab.redox-os.org/YOUR_USERNAME/redox.git

# create branch
git checkout -b add-russh-ssh-support

# make changes
# commit
# push

# create MR via gitlab web ui or glab cli
glab mr create
```

**share MR link in #redox-mrs:matrix.org!**

---

## troubleshooting

### build fails with error 101

**cause**: network timeout during package download

**solutions:**
1. wait for stable internet
2. run overnight when connection is better
3. retry - sometimes it works second time!

### build fails with "inappropriate ioctl"

**cause**: tui (terminal ui) can't run in your terminal

**solution**: add `CI=1` to PODMAN_ENV (disables tui)

### "no such file or directory: autoreconf"

**cause**: trying to build on host instead of in container

**solution**: always use `make all` (not manual cookbook commands on host)

### submodules not found

**cause**: forgot to init submodules

**solution**:
```bash
git submodule update --init --recursive
```

### qemu won't boot

**cause**: another qemu instance running

**solution**:
```bash
killall qemu-system-x86_64
# then try booting again
```

---

## what's next?

### immediate (today/tomorrow)
- ✅ build complete!
- ✅ first boot successful!
- ✅ ion shell explored!
- ⬜ test λ prompt as user
- ⬜ set up ssh access
- ⬜ install grainion via ssh

### short term (this week)
- contribute to redox cookbook
- add russh (pure rust ssh)
- build custom configs
- document everything

### medium term (this month)
- port steel to redox
- run grainorder on redox natively
- contribute drivers/improvements
- help others build redox

### long term (this year)
- self-hosting: build redox ON redox
- grain network running on redox
- bare metal deployment
- risc-v port exploration

---

## the files built (real output)

**our custom redox includes:**

**kernel & core:**
- kernel 0.5.12 (rust microkernel)
- relibc (rust c library)
- base, base-initfs (init system)
- bootloader (uefi + bios)

**shell & utilities:**
- ion (rust shell)
- uutils (rust coreutils)
- coreutils, extrautils, userutils

**system libraries:**
- libgcc, libstdcxx (for compatibility)

**all compiled for**: x86_64-unknown-redox target!

---

## real commands that work

**we verified these in our custom build:**

### shell exploration
```bash
echo $SHELL              # /usr/bin/ion
help                     # see all builtins
which ion                # /usr/bin/ion
```

### system info
```bash
uname -a                 # Redox 0.5.12 x86_64
cat /etc/hostname        # redox
cat /etc/os-release      # version info
```

### user management
```bash
cat /etc/passwd          # see users
cat /etc/group           # see groups (sudo!)
whoami                   # current user
id                       # uid, gid, groups
```

### file operations
```bash
ls -la ~/                # home directory
pwd                      # current path
ls /scheme/              # redox schemes!
```

### ion shell programming
```ion
fn greet name
    echo "Hello from Redox, $name!"
end

greet JennaMarie
# output: Hello from Redox, JennaMarie!
```

---

## understanding relibc (the rust c library)

### what is relibc?

**from the source** (`~/gitlab/redox-os/redox/relibc/README.md`):

> "relibc is a portable POSIX C standard library written in Rust. The motivation is twofold: reduce issues with newlib, and create a safer alternative to a C standard library written in C."

### why this matters

**traditional linux:**
```
applications
    ↓
glibc (c library, written in C)
    ↓
kernel
```

**redox:**
```
applications
    ↓
relibc (c library, written in RUST!)
    ↓
kernel (rust!)
```

**memory safety at EVERY layer!**

### where relibc lives

```bash
# in your build:
~/gitlab/redox-os/redox/relibc/

# explore it:
ls relibc/src/
# see: platform/, header/, pthread/, c_str/, etc.
```

### cross-compiler vs native

**what we did today:**
- built ON ubuntu
- built FOR redox
- using cross-compiler: `x86_64-unknown-redox-gcc`

**future (self-hosting):**
- build ON redox
- build FOR redox  
- using native rust toolchain

**this is the dream!** redox building itself, no ubuntu needed!

---

## ssh setup strategy

### current situation
- redox vm running in qemu
- no copy/paste
- typing everything manually

### the solution: ssh access

**step 1: add ssh to build**

check if ssh package exists:
```bash
cd ~/gitlab/redox-os/redox/cookbook/recipes
find . -name "*ssh*"
```

if found, add to `config/x86_64/minimal.toml`:
```toml
[packages]
ssh = {}  # or whatever the package name is
```

**step 2: add authorized key**

edit `config/x86_64/minimal.toml`, add file config:
```toml
[[files]]
path = "/home/user/.ssh/authorized_keys"
data = """
ssh-ed25519 AAAA... your-public-key-here user@ubuntu
"""
mode = 0o600
```

**step 3: rebuild**

```bash
make all CONFIG_NAME=minimal \
  PODMAN_ENV="--env CI=1 --env PATH=/home/poduser/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin --env PODMAN_BUILD=0"
```

**much faster now!** everything is cached, only new packages build.

**step 4: boot with port forwarding**

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 1024 \
  -smp 2 \
  -drive file=build/x86_64/minimal/harddrive.img,format=raw \
  -device e1000,netdev=net0 \
  -netdev user,id=net0,hostfwd=tcp::2222-:22
```

note: `hostfwd=tcp::2222-:22` forwards ubuntu port 2222 to redox port 22!

**step 5: connect**

```bash
ssh -p 2222 user@localhost
```

**now you can paste!** grainion, steel code, everything!

### alternative: russh contribution

**russh** is a pure rust ssh implementation!

**we could:**
1. get gitlab access (✅ done!)
2. add russh to redox cookbook
3. submit MR to redox team
4. help entire redox community!

**this is angel blue computing** - contributing harmoniously to help everyone.

---

## grainion integration

### what is grainion?

**team 06 module** (virgo / the lovers - precision + choice):
- ion shell configuration
- λ (lambda) prompt
- steel integration (future)

### the λ prompt

**simple version** (3 lines!):

```ion
fn prompt
    echo -n "λ "
end
```

**save to** `~/.config/ion/initrc` to make permanent

### why λ (lambda)?

- **functional programming symbol**
- **clean and minimal**
- **universal recognition**
- **fits the vibe** ⚒️

### testing it

**in your running redox:**

```ion
# define the function
fn prompt
    echo -n "λ "
end

# press enter a few times
# watch the prompt change to: λ
```

beautiful!

### making it permanent

```ion
mkdir -p ~/.config/ion
echo 'fn prompt
    echo -n "λ "
end' > ~/.config/ion/initrc

source ~/.config/ion/initrc
```

**now every time you login: λ prompt!**

---

## understanding the build process

### phase 1: build tools (10-15 min)

```
Compiling redox_installer...
Compiling redoxfs...
Installing to build/fstools/
```

**these create** the tools that will create your os!

### phase 2: container setup (5 min)

```
Building podman image...
Podman ready!
```

**this creates** isolated build environment with all dependencies

### phase 3: cross-compiler (20-30 min)

```
Building relibc...
Building rust toolchain...
Creating sysroot...
```

**this creates** the compiler that runs on ubuntu but outputs redox binaries!

### phase 4: packages (20-40 min)

```
cook base - successful
cook ion - successful
cook kernel - successful
... (all your packages)
```

**this compiles** every program for your redox system!

### phase 5: filesystem creation (2-3 min)

```
Creating partitions...
Installing packages...
Setting up users...
```

**this assembles** everything into bootable image!

**result:** `build/x86_64/minimal/harddrive.img` - YOUR os!

---

## what you actually have now

**a complete operating system:**
- kernel: pure rust microkernel
- libc: relibc (rust c library)
- init: rust-based
- shell: ion (rust)
- utilities: mostly rust
- size: 196mb

**built by you:**
- compiled from source
- understood every error
- debugged every issue
- customized for your needs

**this is angel blue computing:**
- understanding through devotion (stayed with every error)
- harmonic participation (worked with redox build system)
- compassionate comprehension (patient debugging, gentle learning)

---

## connecting to larger grain vision

### redox + ion + steel

**the stack we're building:**

```
applications (grain modules)
    ↓
steel lisp (scripting)
    ↓
ion shell (interactive)
    ↓
relibc (rust c library)
    ↓
redox kernel (rust microkernel)
    ↓
hardware (eventually: risc-v!)
```

**all rust. all safe. all sovereign.**

### grainion's role

grainion configures ion shell for grain development:
- λ prompt (functional programming aesthetic)
- steel integration (when ready)
- grain-friendly environment

### next steps toward grain-on-redox

1. ✅ build redox (done!)
2. ⬜ add ssh (in progress)
3. ⬜ port steel to redox target
4. ⬜ run grainorder.scm on redox
5. ⬜ test grain modules natively

**each step brings us closer!**

---

## resources

### official redox docs
- book: https://doc.redox-os.org/book/
- build instructions: https://doc.redox-os.org/book/podman-build.html
- gitlab: https://gitlab.redox-os.org/redox-os/redox

### redox community
- matrix chat: https://matrix.to/#/#redox-join:matrix.org
- #redox-mrs: merge request discussion
- very welcoming! ribbon approved me quickly!

### related grain repos
- [grainion](https://github.com/teamprecision06/grainion) - ion config
- [grainorder](https://github.com/teamtreasure02/grainorder) - naming system
- [graintime](https://github.com/teamshine05/graintime) - timestamps

---

## philosophy: why we build

### understanding through devotion

we don't just download an iso. we BUILD from source.

**why?**
- understand every component
- know what's running
- can fix what breaks
- can contribute improvements

**devotion leads to understanding.**

### harmonic participation

we don't "conquer" or "dominate" redox. we **participate** with it.

- learn its build system
- follow its conventions
- contribute to its cookbook
- help its community

**harmony over antagonism.**

### compassionate comprehension

when builds fail, we debug **patiently**.

when docs are unclear, we write **better ones**.

when others struggle, we **teach gently**.

**compassion makes us better technologists.**

---

## celebration

**today we:**
- built an entire operating system ⚒️
- from source, in a forest cabin 🌲
- with flaky internet, but succeeded! 💙
- got approved for redox gitlab! 🎉
- explored ion shell deeply! 📚
- understood relibc! 🦀→⚒️
- with jennamarie watching! 💙

**this is real.**

`build/x86_64/minimal/harddrive.img` exists on your machine right now.

**you built that.**

---

## license

dual-licensed under your choice of:
- **mit license** - see [license-mit.md](../license-mit.md)
- **apache license 2.0** - see [license-apache.md](../license-apache.md)

you may use this software under either license, or under any other permissive open source license of your choosing, provided you include attribution to the original authors.

**we believe in maximum freedom for users and developers!** 🌾

---

now == next + 1 💙

**grainorder:** xzvsdn (october 30, 12025, 6:25pm pdt - NEWEST guide!)  
**supersedes:** xzvshb (october 29, 2030 pdt - original guide)  
**voice:** glow g2 (patient teacher) + real experience  
**team:** gemini ♊ / the empress - nurturing understanding  
**status:** COMPLETE - built, booted, explored, documented!  
**energy:** understanding through devotion to redox, harmonic participation with the ecosystem, compassionate comprehension of the learning process

_this guide is born from real experience. every error mentioned, we hit. every solution, we found. every insight, we earned._ 💙⚒️🌾

