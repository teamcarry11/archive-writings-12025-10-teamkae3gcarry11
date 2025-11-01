# grainion - ion shell configuration for redox OS

**grainorder**: xzvsgz  
**timestamp**: 12025-10-30--1035-pdt  
**source**: https://github.com/teamprecision06/grainion  
**org**: teamprecision06  
**team**: team 06 (virgo ♍ / VI. the lovers)  
**author**: kae3g  
**grainmirror**: teamkae3gtravel12 (cross-repo archive)

---

## grainmirror metadata

this is a **grainmirror** of the grainion readme, stored in `kae3g/teamkae3gtravel12` for cross-repo archival.

**dual-archive pattern:**
- **source repo**: `teamprecision06/grainion/xzvsgz-...-team06.md` (local history)
- **grainmirror**: `teamkae3gtravel12/xzvsgz-...-team12.md` (this file - central archive)
- **active readme**: `teamprecision06/grainion/readme.md` (current state)

**grainorder pattern**: each update gets a new grainorder (alphabetically descending = chronologically ascending when sorted a→z)

**next snapshot**: will get grainorder < `xzvsgz` (earlier in alphabet = newer in time)

---

## what are we building here?

imagine you've just booted redox OS for the first time.

you see a prompt. it says `user@redox#` or something similar.

**here's the question:** does your prompt *mean* something? or is it just... there?

**grainion** is about making your shell prompt *intentional*. we're going to configure ion (redox's default shell) to use the **λ (lambda)** prompt.

why lambda? hold that thought - we'll get there. first principles.

---

## what is redox OS?

let me ask you something: **why does an operating system need to be built on C code from the 1970s?**

it doesn't.

**redox OS** is a complete operating system written in **rust** from scratch. not "linux with rust userspace" - the *kernel itself* is rust.

### the redox philosophy:

**microkernel architecture:**
- kernel does *one thing*: message passing between processes
- everything else (drivers, filesystems, networking) runs in userspace
- if a driver crashes, kernel keeps running

**capability-based security:**
- no root user (seriously!)
- every process has explicit capabilities
- you can't accidentally `sudo rm -rf /` because there's no `sudo`

**scheme-based resources:**
- `file://` for filesystem
- `network://` for networking
- `time://` for time services
- everything is a URL, not a file

does this sound familiar? it's how the web works. **redox applies web architecture to OS design.**

---

## why the λ (lambda) prompt?

okay, here's where we get to the heart of it.

your shell prompt is the *first thing you see* every time you open a terminal. you see it hundreds of times a day.

**what does it communicate?**

most prompts say: `$` or `#` or `%` or `>`

these are... arbitrary. they don't *mean* anything.

**λ (lambda) means something:**

### 1. functional programming

lambda represents a function. in scheme (which we use with steel lisp):

```scheme
(lambda (x) (* x 2))
; a function that doubles its input
```

every time you see **λ**, you're reminded: *functions are values. computation is transformation.*

### 2. lambda calculus

in the 1930s, alonzo church invented lambda calculus - a mathematical system that can express *any* computation.

```
λx.x         ; identity: returns input unchanged
λx.λy.x      ; constant: returns first argument
λf.λx.f(f x) ; apply function twice
```

**this is the foundation of all programming.** your prompt reminds you of this.

### 3. minimalism with meaning

compare:
- `user@hostname:/long/path/here$` - cluttered, context-heavy
- `λ` - one character, infinite depth

---

## installation

### step 1: boot redox OS

you need redox running. see our getting-started guide:
- download redox 0.9.0 stable
- boot in QEMU (1GB RAM is plenty)
- log in (user: `user`, password: empty)

### step 2: create ion config directory

```ion
mkdir -p ~/.config/ion
```

### step 3: create minimal config

since redox 0.9.0 doesn't have networking yet, we'll type this manually:

```ion
echo "let PROMPT = \"λ \"" >> ~/.config/ion/initrc
echo "echo \"λ grainion loaded ⚒️\"" >> ~/.config/ion/initrc
```

### step 4: restart ion

open a new terminal or type `ion` to start a new shell.

**you should see:**

```ion
λ grainion loaded ⚒️
λ
```

**beautiful.** ⚒️

---

## the sovereignty question

**do you understand your operating system?**

not "can you use it" - **do you understand how it works?**

linux kernel: **28 million lines of code**  
you'll never read it all. nobody has.

redox kernel: **~100,000 lines of code**  
you *could* read this. in a few weeks of dedicated study.

**this matters** because:

if you don't understand your OS, you don't *own* it. you're *renting* infrastructure you can't audit, can't modify, can't trust.

**sovereignty isn't just about self-hosting.** it's about *comprehension*.

**grainion is tiny:**
- one config file (~60 lines)
- read it in 5 minutes
- understand it completely
- modify it however you want

this is what **sovereign computing** means.

---

## the grain network vision

grainion is part of a larger system: **grain network**.

**the stack:**

```
hardware (framework 16 laptop)
  ↓
hypervisor (QEMU/KVM for testing)
  ↓
OS (redox - rust microkernel)
  ↓
shell (ion - rust shell)
  ↓
lisp (steel - rust scheme)
  ↓
modules (grain - steel libraries)
  ↓
applications (built in steel/rust)
  ↓
sovereignty (you understand it all)
```

**grainion is layer 4:** shell configuration.

**each layer is:**
- **readable** (you can study the source)
- **modifiable** (you can change behavior)
- **educational** (designed to teach)

---

## resources

**redox OS:**
- book: https://doc.redox-os.org/book/
- source: https://gitlab.redox-os.org/redox-os/redox
- chat: https://chat.redox-os.org/

**ion shell:**
- manual: https://doc.redox-os.org/ion-manual/
- source: https://gitlab.redox-os.org/redox-os/ion

**steel lisp:**
- github: https://github.com/mattwparas/steel
- docs: https://mattwparas.github.io/steel/

**grain network:**
- grainion: https://github.com/teamprecision06/grainion
- team 06: https://github.com/teamprecision06
- team 02: https://github.com/teamtreasure02
- team 12: https://github.com/kae3g/teamkae3gtravel12

---

## final reflection

**grainion is for you.**

it's minimal because understanding beats features.  
it's intentional because philosophy beats convenience.  
it's educational because sovereignty beats dependency.

**the λ prompt asks you every time you open a terminal:**

*are you transforming? are you creating? are you understanding?*

**or are you just consuming?**

choose wisely. ⚒️

---

**teamprecision06 (virgo ♍ / VI. the lovers)**  
**ion shell for redox OS**

⚒️ **now == next + 1** ⚒️

---

## license

dual-licensed under your choice of:
- **mit license** - see [license-mit.md](license-mit.md)
- **apache license 2.0** - see [license-apache.md](license-apache.md)

you may use this software under either license, or under any other permissive open source license of your choosing, provided you include attribution to the original authors.

**we believe in maximum freedom for users and developers!** ⚒️

permissive use allowed for all use cases with attribution - commercial, personal, educational, any purpose. fork it, modify it, learn from it, build with it.
