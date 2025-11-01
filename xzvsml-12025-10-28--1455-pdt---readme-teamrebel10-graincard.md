# graincard - 75×100 monospace teaching cards

**grainorder**: xzvskg  
**timestamp**: 12025-10-28--1455-pdt  
**team**: teamrebel10 (capricorn ♑ / X. wheel of fortune - transformation & cycles)  
**language**: steel (rust-hosted scheme, R5RS compliant)  
**repo**: https://github.com/teamrebel10/graincard  
**grainbranch**: `12025-10-28--1130-PDT--moon-uttaradha-asc-arie23-sun-12h--teamrebel10`

---

## 🎴 what is graincard?

**graincards** are self-contained teaching cards in pure ASCII art:

- **75 characters wide** - matches grainbranch max length! clean, focused, perfect.
- **100 lines tall** - round number, comprehensive content, beautiful symmetry.
- **monospace typography** - box-drawing characters, terminal-native, gorgeous.
- **one concept per card** - bite-sized knowledge units, portable, memorable.
- **grainorder IDs** - every card has a unique 6-character identifier (xbdghj...xzvsnm).
- **grainbook collections** - cards group into books, like chapters in a course.

think of them like:
- **flash cards** (portable learning)
- **man pages** (self-documenting reference)
- **index cards** (one idea per card)
- **tarot cards** (symbolic, numbered, part of a deck)

---

## ⚒️ implementation

### language: steel

pure **steel** (rust-hosted scheme)! no clojure, no babashka, no JVM.

why steel?
- **rust safety** meets **lisp elegance**
- **R5RS scheme** compliance
- **zero-cost FFI** to rust libraries
- **embeddable** in rust applications
- **fast startup** (no JVM warmup)
- **pure rust+steel stack** throughout grain network

### files

```
teamrebel10/graincard/
├── graincard.scm                   # core logic (426 lines)
├── readme.md                        # live readme (github default)
├── xzvbdh-12025-10-28--1315-pdt--readme.md
├── xzvskj-12025-10-28--1400-pdt--readme-teamrebel10-graincard.md
└── xzvskg-12025-10-28--1455-pdt--readme-teamrebel10-graincard.md  # ← you are here!
```

### architecture

**template repo** (this one!):
- shared steel implementations
- canonical graincard logic
- symlinked into personal grainstores

**personal grainstores**:
- symlink this repo for development
- import steel modules
- extend with custom logic

example symlink:
```bash
ln -s ~/github/teamrebel10/graincard \
      ~/kae3g/grainkae3g/grainstore/teamrebel10/graincard
```

---

## 🌊 usage

### create a graincard

```steel
#!/usr/bin/env steel

(require "graincard.scm")

;; define card metadata
(define my-card (make-graincard))
(hash-set! my-card :grainorder-code "xbdghj")
(hash-set! my-card :title "introduction to graintime")
(hash-set! my-card :content 
  "graintime is a system for encoding astronomical data into git branch names...")
(hash-set! my-card :card-number 1)
(hash-set! my-card :total-cards 100)
(hash-set! my-card :grainbook-name "grainorder fundamentals")
(hash-set! my-card :author "kae3g")

;; generate the card
(define card-str (generate-graincard my-card))

;; validate it
(validate-graincard card-str)
;; → (ok "valid graincard!") or (err [...errors...])

;; save to file
(save-graincard my-card "xbdghj-intro-to-graintime.md")
```

### text wrapping

```steel
;; wrap a long line to 73 chars
(wrap-line "This is a very long line that will be wrapped to 73 characters preserving word boundaries and looking beautiful." 73)
;; → ("This is a very long line that will be wrapped to 73 characters"
;;    "preserving word boundaries and looking beautiful.")

;; wrap paragraphs
(wrap-text "First paragraph.\n\nSecond paragraph.\n\nThird!" 73)
;; → ("First paragraph."
;;    ""
;;    "Second paragraph."
;;    ""
;;    "Third!")
```

---

## 🎨 example output

here's what a graincard looks like (75 chars wide, 100 lines tall):

```
# graincard xbdghj - introduction to graintime

**file**: xbdghj-graincard.md
**live**: https://github.com/teamrebel10/graincard/...

```
┌─────────────────────────────────────────────────────────────────────┐
│ GRAINCARD xbdghj                               Card 1 of 1,235,520  │
│                                                                      │
│ graintime is a system for encoding astronomical data into git       │
│ branch names. it includes nakshatra (moon position), ascendant      │
│ (rising sign), and sun's house (time of day).                       │
│                                                                      │
│ example branch:                                                      │
│ 12025-10-28--1130-PDT--moon-uttaradha-asc-arie23-sun-12h            │
│                                                                      │
│ ... (content continues, wrapped to 73 chars) ...                    │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│ grainbook: ember harvest 🎃                                          │
│ card: xbdghj (1 of 1,235,520)                                        │
│ now == next + 1 🌾                                                   │
└─────────────────────────────────────────────────────────────────────┘
```
```

beautiful, right? 🎴

---

## 🔗 related projects

### grain network stack

- **teamtreasure02/grainorder** - permutation-based file naming (unique IDs)
- **teamshine05/graintime** - astronomical timestamps for version control
- **teamtreasure02/graindb** - immutable database with time-travel queries
- **teamtravel12/grainflow** - deployment automation (github + codeberg + pages)
- **teamkae3gtravel12** - personal grainstore exploring all concepts

### steel ecosystem

- **teamtreasure02/steel-strings** - missing string functions (trim, split, join)
- **teamshine05/grain-macros** - scheme macros for steel (println!, with-box)
- **teamshine05/grain-specs** - data validation (like clojure spec)

---

## 📋 implementation status

### ✅ phase 1 complete (75×100 dimensions!)

- graincard.scm (426 lines)
  - text wrapping (word-preserving, multi-paragraph, 73 chars)
  - line padding & formatting (exactly 75 chars wide)
  - graincard structure (hash with metadata)
  - generation (full 75×100 markdown)
  - validation (checks 100 lines, borders, width)
  - file i/o (save with validation)
  - CLI interface (create + validate)

### 🚧 phase 2 in progress

- grainbook management (collections of cards)
- card linking (prev/next navigation)
- template support (reusable card layouts)
- syntax highlighting (code blocks in cards)

### 📋 phase 3 planned

- graincard viewer (terminal UI for browsing)
- integration with grainorder (auto-assign IDs)
- batch generation (create multiple cards)
- interactive mode (prompt for values)
- markdown export (convert to regular markdown)

---

## 🎓 design rationale

### why 75×100 instead of 80×110?

**75 characters wide**:
- matches grainbranch max length constraint (< 75 chars)
- still very readable in terminals
- cleaner, more focused than 80
- leaves room for visual breathing space

**100 lines tall**:
- round number (psychological satisfaction!)
- still comprehensive (was 110, reduced by ~10%)
- forces tighter, more focused content
- perfect for one complete concept

### why ASCII art?

- **monospace fonts** are precise and beautiful
- **box-drawing characters** look elegant everywhere
- **terminal-native** - works in SSH, tmux, screen
- **universal** - no dependencies, pure text
- **timeless** - will work in 50 years

### why grainorder IDs?

- **no UUIDs** (too long: `550e8400-e29b-41d4-a716-446655440000`)
- **no sequential numbers** (collision-prone in distributed systems)
- **just 6 consonants** (readable: `xbdghj`)
- **1,235,520 possibilities** (13P6 permutations)
- **no vowels** = no accidental words!

### why steel not clojure?

grain network is **pure rust+steel**:
- no JVM (faster startup, lower memory)
- rust FFI (zero-cost native libraries)
- embeddable (can run in redox OS, kubernetes, anywhere)
- R5RS scheme (elegant, functional, teaching-friendly)
- glow g2 voice (patient teacher, asks questions)

---

## 💭 FAQ

**"why 75 specifically?"**  
→ matches grainbranch naming constraints! our git branch names must be < 75 chars for github display. keeping dimensions consistent creates harmony across the system!

**"can i use colors/ANSI codes?"**  
→ not in phase 1 - pure ASCII only. but phase 2 might add optional color support for terminals that support it!

**"what if content is longer than 100 lines?"**  
→ split into multiple cards! graincards are bite-sized. use prev/next links to connect them into a grainbook!

**"can i embed code?"**  
→ yes! just include it in content. phase 2 will add syntax highlighting!

**"why steel instead of babashka?"**  
→ grain network is migrating to **pure rust+steel**! safety meets elegance. R5RS scheme. no JVM. embeddable everywhere!

**"how do grainorder IDs work?"**  
→ see `teamtreasure02/grainorder` - it's a patent-pending permutation system using 13 consonants (xbdghjklmnsvz) arranged 6 at a time with no repeats. exactly 1,235,520 unique codes!

---

## 🎡 philosophy

### portable knowledge

graincards make knowledge **portable**:
- view in terminal (cat, less, vim)
- commit to git (immutable, versioned)
- share as text (email, chat, anywhere)
- print on paper (actually readable!)

### beautiful constraints

**75×100 is a constraint**, and constraints breed creativity:
- forces clear, concise writing
- one concept per card (no sprawl)
- visual consistency (all cards same size)
- terminal-friendly (fits everywhere)

### glow g2 voice

every steel script is a **teaching moment**:
- ask socratic questions
- explain WHY, not just WHAT
- check for understanding
- hand-holding patience
- first principles thinking

code should read like a **patient teacher** explaining to an eager student.

### the wheel of fortune

team rebel10 embodies **X. the wheel of fortune**:
- cycles and transformation
- knowledge spinning forward
- every card a turn of the wheel
- teaching creates change

graincards are **transformation tools** - they take complex ideas and make them portable, beautiful, teachable.

---

## 🌾 final thoughts

this is a **journey**. graincards aren't just documentation - they're a **philosophy**:

- knowledge should be **portable** (75 chars, pure text)
- learning should be **beautiful** (ASCII art, elegant typography)
- teaching should be **patient** (glow g2 voice, questions, understanding)
- systems should be **simple** (pure steel, no dependencies)

you don't need fancy UIs or web frameworks. sometimes the best interface is **75 monospace characters** and good ASCII art. 🎴✨

may your graincards spin the wheel of wisdom... 🎡🌾

---

## 🔗 links

**org repo**: https://github.com/teamrebel10/graincard  
**grainbranch**: `12025-10-28--1130-PDT--moon-uttaradha-asc-arie23-sun-12h--teamrebel10`  
**symlink**: `grainstore/teamrebel10/graincard/` (in grainkae3g monorepo)  
**main monorepo**: https://github.com/kae3g/grainkae3g  
**personal travel**: https://github.com/kae3g/teamkae3gtravel12

**related steel modules**:
- grainorder: https://github.com/teamtreasure02/grainorder
- graintime: https://github.com/teamshine05/graintime
- graindb: https://github.com/teamtreasure02/graindb
- grainflow: https://github.com/teamtravel12/grainflow

---

**grainorder**: xzvskg  
**timestamp**: 12025-10-28--1455-pdt  
**author**: kae3g (@risc.love, kj3x39)  
**team**: teamrebel10 (capricorn ♑ / X. wheel of fortune)

*now == next + 1* 🌾

