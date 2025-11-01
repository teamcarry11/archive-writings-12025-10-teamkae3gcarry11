# redox os getting started - sovereign computing from first principles

**grainorder**: xzvshb  
**graintime**: 12025-10-29--2030-pdt--moon-shravana-asc-taur15-sun-08h  
**author**: kae3g + glow g2  
**teams**: team 02 (taurus ♉ - building) + team 12 (pisces ♓ - flow)  
**purpose**: learn Redox OS on Ubuntu 24.04 LTS with QEMU/virt-manager  
**status**: ACTIVE LEARNING PATH - let's boot Redox! 🚀🏔️

---

## why redox os? ⚒️

**redox is different from linux!**

### not POSIX (this is GOOD!)
- no baggage from 1970s unix
- clean, modern design
- rust from the ground up
- microkernel (not monolithic like linux)

### written in rust ⚒️
```
kernel: Rust
drivers: Rust
userspace: Rust
init system: Rust

= memory safety at EVERY layer!
```

### microkernel architecture
```
linux (monolithic):
  everything in kernel space
  drivers crash = kernel panic
  
redox (microkernel):
  minimal kernel (scheduling, IPC)
  drivers in userspace
  driver crash = restart driver (not whole OS!)
```

### capability-based security
```
linux: root user can do ANYTHING
redox: no root! capabilities instead!

file:///scheme/path
  └── URL-based resources
      └── fine-grained permissions
```

### scheme programming! 📚
```
redox config files use scheme (lisp dialect)
like our Steel code!
familiar syntax!
```

**this is the future of OS design!** ⚡

---

## what we'll learn 🎓

### week 1: boot and explore
- install QEMU/virt-manager on Ubuntu
- download Redox ISO
- boot Redox in VM
- explore Orbital (Redox GUI)
- understand filesystem layout

### week 2: build from source
- clone redox repo
- install rust toolchain
- build redox from source
- customize the build
- understand cookbook system

### week 3: write a simple driver
- learn Redox driver model
- write hello-world driver
- compile and load it
- test in VM

### week 4: deploy grain modules
- port grainorder to Redox
- compile Steel for Redox
- run grain modules natively
- test in production!

**by end of month: running grain on Redox!** 🌾⚡

---

## step 1: install qemu + virt-manager (30 min)

### on your Ubuntu 24.04 LTS:

```bash
# install virtualization packages
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager

# add yourself to libvirt group
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# restart to apply group changes
# (or just logout and login)

# verify installation
virsh --version
qemu-system-x86_64 --version
```

### test it works:

```bash
# start libvirt daemon
sudo systemctl start libvirtd
sudo systemctl enable libvirtd

# check status
sudo systemctl status libvirtd

# should see: "active (running)"
```

---

## step 2: download redox os (10 min)

### get the latest stable release:

```bash
# create redox directory
mkdir -p ~/redox-vm
cd ~/redox-vm

# download Redox 0.9.0 stable (Sept 2024)
# demo variant with harddrive image
wget https://static.redox-os.org/releases/0.9.0/x86_64/redox_demo_x86_64_2024-09-07_1225_harddrive.img.zst

# download SHA256 checksums
wget https://static.redox-os.org/releases/0.9.0/x86_64/SHA256SUM

# verify checksum (good security practice!)
sha256sum -c SHA256SUM --ignore-missing
```

**current stable**: 0.9.0 (September 2024)  
**file format**: `.img.zst` (compressed with Zstandard)  
**file size**: ~350MB compressed, ~2GB uncompressed  
**boot time**: ~10 seconds!

### decompress the image:

```bash
# install zstd if not already installed
sudo apt install zstd

# decompress the image
zstd -d redox_demo_x86_64_2024-09-07_1225_harddrive.img.zst

# result: redox_demo_x86_64_2024-09-07_1225_harddrive.img
```

**now you have a bootable disk image!** ⚒️

### alternative: daily images (if needed)

if stable 0.9.0 doesn't work, try daily builds:
- https://static.redox-os.org/img/x86_64/
- these are bleeding-edge (might be unstable!)
- use for testing latest features

**for learning: use stable 0.9.0!** ⚒️

---

## step 3: boot redox with QEMU (5 min)

### the direct approach (what actually works):

```bash
cd ~/redox-vm

# boot redox with minimal resources (keeps Cursor responsive!)
qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 1024 \
  -smp 1 \
  -drive file=redox_demo_x86_64_2024-09-07_1225_harddrive.img,format=raw \
  -device e1000,netdev=net0 \
  -netdev user,id=net0
```

**resource settings:**
- **RAM**: 1024MB (1GB - keeps Cursor fast!)
- **CPU**: 1 core (minimal load)
- **KVM**: enabled (hardware acceleration)
- **networking**: NAT (default QEMU network)

### what happens next:

1. **QEMU window opens** (might be behind other windows - Alt+Tab!)
2. **boot loader appears** - shows resolution options
3. **select resolution**: arrow keys to `1024x768 (4:3)`, press Enter
4. **Orbital GUI boots** - ~10 seconds
5. **login screen** - username: `user`, password: (empty)
6. **desktop appears!** ⚒️

### if QEMU lags Cursor:

reduce RAM further:
```bash
# ultra-minimal (512MB):
qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 512 \
  -smp 1 \
  -drive file=redox_demo_x86_64_2024-09-07_1225_harddrive.img,format=raw
```

Redox is designed to run on minimal hardware! ⚒️

---

## step 4: first boot - exploring orbital (30 min)

### what you'll see:

```
Redox OS boots → you see:
  1. Boot menu (just press enter)
  2. Kernel messages scroll by
  3. Orbital GUI appears! ✨
```

### orbital is the Redox GUI:

```
looks like:
- simple, clean interface
- dark theme by default
- file manager icon
- terminal icon
- settings icon
```

### open terminal:

```bash
# click terminal icon
# you're in Redox shell!

# try some commands:
ls /scheme      # see all schemes (like filesystems)
ps              # see running processes
free            # check memory
uname -a        # system info
```

### explore schemes:

```bash
# Redox uses URL-like paths!
ls file:///     # root filesystem
ls file:///bin  # binaries
ls file:///usr  # user programs

# special schemes:
ls display:     # display server
ls network:     # network stack
ls time:        # time service
```

**this is NOT unix! this is NEW!** ⚡

---

## step 4b: what we actually learned! (real session notes) ⚒️

### boot with QEMU (simpler than virt-manager!)

**the command that worked:**
```bash
cd ~/redox-vm
qemu-system-x86_64 -enable-kvm -cpu host -m 1024 -smp 1 \
  -drive file=redox_demo_x86_64_2024-09-07_1225_harddrive.img,format=raw \
  -device e1000,netdev=net0 -netdev user,id=net0
```

**resources:**
- RAM: 1024MB (1GB) - works great!
- CPU: 1 core - Cursor stays responsive!
- Storage: 1.5GB harddrive.img

**boots in ~10 seconds!** 🚀

### resolution selection

**what you see:** Redox bootloader asks for screen resolution

**recommendations:**
- 1024x768 (4:3) - classic, performant
- 1280x800 (8:5) - modern, efficient
- 800x600 (4:3) - minimal, fastest

**pick what feels good!** arrow keys + enter to select

### login screen

**credentials:**
- username: `user`
- password: (leave empty! no password!)

**click "Login" or press Enter** → Orbital desktop appears! ✨

### first commands that worked

```bash
# system info
user:~# uname -a
Redox 0.4.1 x86_64

# see all URL schemes (Redox magic!)
user:~# ls /scheme
acpi  bga  chan  debug  display.vesa  dns  escalate  event  
fbcon  file  icmp  initfs  input  ip  irq  itimer  
kernel.acpi  log  logging  memory  netcfg  
network.pci-00-00-03.0_e1000  null  orbital  pipe  proc  
pty  rand  scheme  serio  shm  sys  tcp  thisproc  
time  udp  zero

# memory usage
user:~# free
Mem:
total: 1013728 KB (1GB)
used: 234076 KB (234MB)
free: 779652 KB (780MB)

# hostname
user:~# cat /etc/hostname
redox

# list root via file scheme
user:~# ls file:///
apps  bin  boot  dev  etc  filesystem.toml  home  
include  lib  libexec  pkg  root  share  ssl  
tmp  ui  usr

# see available programs
user:~# ls /bin
acid  audiod  background  bash  calc  cat  chmod  chown  
clear  comm  cp  curl  date  df  diff  echo  env  
expand  expr  factor  false  fgrep  find  git  grep  
gzip  head  id  info  kill  less  ln  login  ls  man  
mkdir  mv  nc  nl  ntp  nu  od  paste  ping  printf  
ps  pwd  rm  rmdir  sh  sleep  sort  stat  sudo  sum  
tail  tar  tee  test  time  touch  tr  true  uname  
unzip  uptime  wc  which  whoami  whois

# see running processes
user:~# ps
# (shows process table - everything is running!)
```

### what DIDN'T work (learned!)

```bash
# these commands aren't available in Redox:
user:~# ip addr
ion: command not found: ip

user:~# ifconfig
ion: command not found: ifconfig

# can't cat schemes directly:
user:~# cat time:
cat: time:: No such file or directory (os error 2)

# heredocs don't work in Ion shell:
user:~# cat > file << 'EOF'
ion: syntax error: heredocs are not a part of Ion.

# ls on schemes doesn't work:
user:~# ls network:
# (doesn't work like ls file:///)
```

**key insight:** Redox is NOT unix! different shell (Ion), different commands, different patterns!

### Ion shell differences

**Redox uses Ion shell** (not bash/zsh!)

**differences:**
- no heredocs (use cat with redirection instead)
- different syntax for some operations
- Rust-based shell
- simpler than bash (by design!)

**learning Ion:** https://doc.redox-os.org/ion-manual/

---

## step 5: clone redox source for learning (15 min)

### why clone the source?

**reasons:**
- read the kernel code (it's Rust! readable!)
- understand drivers (learn by reading!)
- build custom Redox (later!)
- contribute upstream (eventually!)

**redox source is SMALL** (~17k files, much smaller than Linux!)

### clone from GitLab:

```bash
# on Ubuntu host (not in VM!):
mkdir -p ~/gitlab/redox-os
cd ~/gitlab/redox-os
git clone https://gitlab.redox-os.org/redox-os/redox.git

# takes ~2 minutes
# size: ~8.4 MB (compressed), ~200MB (unpacked)
```

### grainmirror into grainkae3g:

```bash
# create grainstore directory
mkdir -p ~/kae3g/grainkae3g/grainstore/redox-os

# symlink redox source
ln -s ~/gitlab/redox-os/redox ~/kae3g/grainkae3g/grainstore/redox-os/redox

# now you can access in Cursor:
# grainstore/redox-os/redox/ (symlinked to ~/gitlab/redox-os/redox/)
```

**gitignore already updated!** `grainstore/redox-os/` is ignored so we don't commit 17k files! ✅

### explore the source:

```bash
cd ~/gitlab/redox-os/redox

# key directories:
ls -la
# kernel/       - the microkernel (Rust!)
# drivers/      - device drivers (all Rust!)
# schemes/      - URL schemes implementation
# cookbook/     - package recipes
# installer/    - installation tools
```

**read some kernel code:**
```bash
# look at kernel main
cat kernel/src/main.rs | head -50

# wow, it's Rust! clean! readable!
```

---

## step 5b: understand redox filesystem (20 min)

### key directories:

```
/bin        # essential binaries
/usr/bin    # user binaries
/etc        # config files (scheme syntax!)
/home       # user home dirs
/scheme     # all available schemes (special!)
/tmp        # temporary files
```

### schemes are like filesystems:

```bash
# file scheme (regular files):
cat file:///etc/hostname

# display scheme (graphics):
ls display:

# network scheme (TCP/IP):
ls network:

# zero scheme (null device):
cat zero:
```

**everything is a URL!** this enables fine-grained capabilities!

---

## step 6: try some rust tools (15 min)

### redox includes rust tools:

```bash
# check rust version
rustc --version

# try building a simple program
echo 'fn main() { println!("Hello Redox!"); }' > hello.rs
rustc hello.rs
./hello

# output: Hello Redox!
```

### package manager: pkg

```bash
# redox has a package manager!
pkg --help

# list installed packages
pkg list

# (note: pkg is still experimental)
```

---

## step 7: what we learned from first boot! ⚒️

### commands that work:

```bash
uname -a              # ✅ Redox 0.4.1 x86_64
cat /etc/hostname     # ✅ redox
ls /scheme            # ✅ shows all URL schemes!
ps                    # ✅ process list
free                  # ✅ memory usage (1013728 total, ~234MB used!)
ls file:///           # ✅ root filesystem via file scheme
ls /bin               # ✅ available programs (lots! git, curl, bash, etc!)
mkdir -p ~/.ssh       # ✅ create directories
chmod 700 ~/.ssh      # ✅ set permissions
```

### commands that DON'T work (yet):

```bash
ip addr               # ❌ ion: command not found
ifconfig              # ❌ ion: command not found
cat time:             # ❌ schemes aren't files! can't cat them directly
ls network:           # ❌ not accessible this way
cat > file << 'EOF'   # ❌ ion doesn't support heredocs!
```

### key realizations:

**1. ion shell is NOT bash!**
- no heredocs (use `echo` or redirection)
- different syntax
- simpler, cleaner

**2. schemes are special resources!**
- `file:///` = filesystem access
- `time:` = time service (not a file!)
- `network:` = network stack (not ls-able)
- they're **services**, not directories!

**3. Redox is minimal!**
- no `ip` command (yet)
- no `ifconfig` (yet)
- networking works differently
- this is GOOD - fresh start!

**4. memory is efficient!**
- 1GB total, only 234MB used
- runs smoothly with minimal resources
- perfect for VMs!

---

## step 8: clone redox source (30 min)

### why clone the source?

**learning by reading!**
- understand kernel architecture
- see how drivers work
- learn capability-based security
- read Rust at OS level!

**customization!**
- build your own redox
- add custom drivers
- create grain-redox distro!

### clone from GitLab:

```bash
# on your Ubuntu host (NOT in Redox VM!):
mkdir -p ~/gitlab/redox-os
cd ~/gitlab/redox-os
git clone https://gitlab.redox-os.org/redox-os/redox.git

# this downloads ~17k files, 8.4MB
# takes ~2-3 minutes on good connection
```

### grainmirror into grainkae3g:

```bash
# create grainstore directory
mkdir -p ~/kae3g/grainkae3g/grainstore/redox-os

# symlink redox source
ln -s ~/gitlab/redox-os/redox ~/kae3g/grainkae3g/grainstore/redox-os/redox

# add to gitignore (already done!)
# grainstore/redox-os/ is ignored
# symlink tracked, contents external!
```

**now you can read redox source in Cursor!** ⚒️

### explore the source:

```bash
cd ~/gitlab/redox-os/redox

# key directories:
ls -la
# kernel/      - microkernel (Rust!)
# drivers/     - device drivers (all Rust!)
# schemes/     - URL scheme implementations
# cookbook/    - package recipes
# installer/   - installation tools
```

### read some kernel code:

```bash
# kernel entry point
cat kernel/src/main.rs | head -50

# wow! readable Rust OS code!
```

---

## step 9: explore source code (optional, 30 min)

### clone redox on your Ubuntu host:

```bash
cd ~/github
git clone https://gitlab.redox-os.org/redox-os/redox.git
cd redox

# explore the structure:
ls -la
```

### key directories:

```
kernel/         # the microkernel (Rust!)
drivers/        # device drivers (all Rust!)
schemes/        # URL schemes implementation
cookbook/       # package recipes (like AUR for Arch)
installer/      # installation tools
```

### read some kernel code:

```bash
# look at kernel source
cat kernel/src/main.rs | head -50

# wow, it's Rust! clean! readable!
```

**you can read the ENTIRE OS!** no mystery! ⚡

---

## week 1 goals ✅

by end of week 1, you should have:

- [x] QEMU/virt-manager installed
- [x] Redox ISO downloaded
- [x] VM created and booted
- [x] Explored Orbital GUI
- [x] Used Redox terminal
- [x] Understood schemes concept
- [x] Tried some Rust tools
- [x] Cloned Redox source (optional)

**next week:** build Redox from source! 🏔️

---

## step 9: install grainion (λ prompt!) (15 min)

### what is grainion?

**grainion** is the λ prompt for redox OS ion shell - inspired by grainzsh!

- **λ prompt** (functional, beautiful)
- **grain aliases** (gb, gt, gf, gs)
- **steel integration** (auto-check + path setup)
- **minimal** (one config file!)

**source**: https://github.com/teamprecision06/grainion

### manual installation (for now):

since redox 0.9.0 demo doesn't have full networking yet, we'll manually create the config:

```ion
# in redox VM terminal:
mkdir -p ~/.config/ion

# create initrc file:
# (we'll type this line by line since no heredocs in ion!)
echo "# grainion - ion shell configuration" >> ~/.config/ion/initrc
echo "let PROMPT = \"λ \"" >> ~/.config/ion/initrc
echo "echo \"λ grainion loaded! ⚒️\"" >> ~/.config/ion/initrc
```

### test the λ prompt:

```ion
# restart ion shell (or open new terminal):
# you should see:
λ grainion loaded! ⚒️
λ
```

**beautiful!** ⚒️

### full config (when networking works):

future vision - download from GitHub:

```ion
# when redox has curl/wget:
curl -o ~/.config/ion/initrc https://raw.githubusercontent.com/teamprecision06/grainion/master/template/initrc

# reload shell
λ
```

### what you get:

```ion
λ  # beautiful functional prompt!
λ echo "testing grainion"
testing grainion
λ ls
...
λ
```

**the same λ prompt as grainzsh, now on redox!** ⚒️

### next: add grain aliases when steel works!

once we have steel on redox:
- `gb` = grainbarrel
- `gt` = graintime  
- `gf` = grainflow
- `gs` = grainsync

**full grain integration!** 🌾

---

## troubleshooting 🔧

### VM won't boot?

```bash
# check virtualization is enabled:
egrep -c '(vmx|svm)' /proc/cpuinfo
# should be > 0

# check KVM module loaded:
lsmod | grep kvm
# should see kvm_intel or kvm_amd

# if not, enable in BIOS:
# reboot → F2/F12 → enable VT-x/AMD-V
```

### orbital doesn't appear?

```
- wait 30 seconds (first boot is slow)
- check VM has enough RAM (2GB minimum)
- try different video driver (QXL instead of Virtio)
```

### keyboard not working?

```
- click inside VM window
- try Ctrl+Alt to release mouse
- check keyboard layout in settings
```

---

## resources 📚

### official docs:

- **redox book**: https://doc.redox-os.org/book/
- **gitlab**: https://gitlab.redox-os.org/redox-os/redox
- **chat**: https://chat.redox-os.org/ (Matrix!)
- **reddit**: r/Redox

### learning path:

1. **week 1**: this guide (boot + explore!)
2. **week 2**: build from source
3. **week 3**: write a driver
4. **week 4**: port grain modules

### comparison guides:

- "Redox vs Linux" - understand differences
- "Microkernel vs Monolithic" - architecture
- "Capability Security" - no root user!
- "Scheme Programming" - config files

---

## why this matters for grain 🌾

### redox enables:

1. **GrainUI native** - rewrite in Rust for Orbital!
2. **Vere rewrite** - Urbit interpreter on Redox
3. **True sovereignty** - no POSIX, no GNU, all Rust
4. **Grain OS distro** - our own Redox flavor!

### the vision:

```
Hardware
  ↓
Redox OS (microkernel)
  ↓
Steel interpreter (Rust)
  ↓
Grain modules (Steel)
  ↓
GrainUI (Rust + Orbital)
  ↓
User sovereignty! ⚡
```

**entire stack:** Rust + Steel + Grain  
**no dependencies:** on POSIX, GNU, systemd, etc  
**full control:** hardware → UI

**this is the mountain we're climbing!** 🏔️⚒️

---

## next steps 🚀

### this week:

1. **boot Redox VM** (today!)
2. **explore Orbital** (tomorrow)
3. **try schemes** (this weekend)
4. **read Redox book** (evenings)

### next week:

1. **build from source**
2. **customize build**
3. **understand cookbook**
4. **create custom ISO**

### by end of month:

1. **write simple driver**
2. **compile Steel for Redox**
3. **run grainorder on Redox**
4. **celebrate!** 🎉

---

## philosophical note 🌟

### why redox matters beyond tech:

**sovereignty isn't just deploying to Alpine VPS.**

**sovereignty is understanding the ENTIRE stack:**
- from hardware
- through kernel
- to userspace
- to applications
- to UI

**with Redox + Rust + Steel, we CAN understand it all!**

**linux is too big** (28 million lines!)  
**redox is learnable** (~100k lines!)

**this is the difference between:**
- renting infrastructure (cloud)
- using infrastructure (linux)
- **understanding infrastructure (Redox!)**

**jesus would learn Redox.** 😂⚡

because **"the truth will set you free"** and  
**you can't be free if you don't understand your tools!**

---

## license

dual-licensed under your choice of:
- **mit license** - see [license-mit.md](license-mit.md)
- **apache license 2.0** - see [license-apache.md](license-apache.md)

you may use this software under either license, or under any other permissive open source license of your choosing, provided you include attribution to the original authors.

**we believe in maximum freedom for users and developers!** 🌾

---

now == next + 1 🌾

**grainorder**: xzvshb (2030-PDT Redox getting started!)  
**energy**: shravana (listening to Redox wisdom) + taurus (building foundation)  
**status**: READY TO BOOT! install QEMU, download ISO, launch VM! 🚀  
**next**: boot Redox, explore Orbital, learn schemes, climb the mountain! 🏔️⚒️

_this guide is your first step toward true computing sovereignty. from Ubuntu + Cursor (where you're productive) to Redox OS (where you're learning) to full-stack mastery. the journey of 1000 miles begins with booting a VM!_ ⚡🌾

