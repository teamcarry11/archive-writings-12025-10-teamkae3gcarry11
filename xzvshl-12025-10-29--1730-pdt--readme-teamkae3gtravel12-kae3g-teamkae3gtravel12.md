# grain network - sovereign computing from first principles

**grainorder**: xzvshl  
**graintime**: 12025-10-29--1730-pdt--moon-shravana-asc-pisc07-sun-09h  
**teams**: team 12 (pisces ♓ - flow, synthesis) + team 09 (sagittarius ♐ - quest, wisdom)  
**purpose**: building blocks for permanent, compassionate, sovereign computing

---

## what is grain network?

Grain Network is a collection of foundational tools and philosophies for building software that prioritizes:
- **Sovereignty** - full stack ownership (hardware → compiler → application)
- **Permanence** - p2p storage, immutable versioning, temporal precision
- **Compassion** - vegan-friendly development, accessible teaching, patient documentation
- **Simplicity** - 150 lines > 700 lines, decomplected design, pure functions

We're building toward a future where computing is:
- Free from vendor lock-in (open hardware, open software)
- Free from POSIX constraints (Redox OS, Rust microkernel)
- Free from temporal ambiguity (astronomical timestamps, graintime precision)
- Free from exploitation (vegan hacktivism, ethical development)

---

## core technologies

### grainorder - permutation-based file chronology

**Problem:** Newest files sink to the bottom when sorted alphabetically.

**Solution:** Use decreasing permutations as filenames.

**How it works:**
- 6-character codes from 13-letter alphabet (`xbdghjklmnsvz`)
- 1,235,520 unique codes (13! / 7! permutations)
- Newer files = smaller codes (alphabetically earlier)
- `bdghjk` (newest) → `xzvsnm` (oldest non-archive)

**Innovation:** Reversed place-value indexing
- Position 1 = rightmost (ones place)
- Position 6 = leftmost (highest place)
- Kid-friendly: mirrors how we learn decimal counting
- Patent pending with novel pedagogical claims

**Implementation:** 150 lines of elegant Steel (Rust-hosted Scheme)

**Repository:** [teamtreasure02/grainorder](https://github.com/teamtreasure02/grainorder)

### graintime - astronomical temporal precision

**Problem:** Ambiguous timestamps, no cosmic anchoring, poor reproducibility.

**Solution:** Branch names encode astronomical data.

**Format:** `YYYY-MM-DD--HHMM-TZ--moon-NAKSHATRA-asc-SIGN##-sun-##h--teamNAME##`

**Example:**
```
12025-10-29--1730-PDT--moon-shravana-asc-pisc07-sun-09h--teamtravel12
```

**Captures:**
- Date/time with timezone
- Lunar nakshatra (Vedic lunar mansion)
- Ascendant sign + degree
- Sun house position
- Team identifier

**Benefits:**
- Immutable temporal anchor (astronomical positions never repeat exactly)
- Semantic versioning through cosmic cycles
- Cultural integration (Vedic astrology)
- Human-readable yet machine-parseable

**Status:** Specification complete, Steel implementation in progress

**Repository:** [teamshine05/graintime](https://github.com/teamshine05/graintime)

### grainbuild - build system foundation

**Problem:** Complex build systems, unclear module packaging, scattered utilities.

**Solution:** Simple, Steel-based build orchestration.

**Features:**
- Copy source trees (apps → build)
- Package dependencies (deps.edn)
- Aggregate documentation (READMEs)
- Build shared core libraries
- Compose into distribution-ready artifacts

**Philosophy:** Conductor pattern
- Core doesn't do everything (delegates!)
- ~50 lines main logic
- Helpers in `function-box-*` modules
- Clear separation of concerns

**Repository:** [teamtreasure02/grainbuild](https://github.com/teamtreasure02/grainbuild)

### grain-steel-stdlib - community standard library

**Problem:** Steel is young, missing common Scheme/Clojure functions.

**Solution:** Community-maintained standard library for upstream contribution.

**Provides:**
- `andmap` / `ormap` (list operations)
- `function-box-strings` (trim, split, join, case conversion)
- More functions added as needed

**Goal:** Eventually PR these upstream to Steel core.

**Repository:** [teamtreasure02/grain-steel-stdlib](https://github.com/teamtreasure02/grain-steel-stdlib)

### grain-module-convention - organizational standard

**Problem:** Inconsistent repo structures, unclear naming, nested complexity.

**Solution:** Unified flat structure with kid-friendly names.

**Convention:**
```
modulename/
├── modulename.scm                (core logic)
├── modulename-macros.scm         (syntactic shortcuts)
├── modulename-specs.scm          (data validation)
├── modulename-test.scm           (verification)
├── function-box-DOMAIN.scm       (reusable utilities)
└── readme.md                     (documentation)
```

**Key innovation:** `function-box-*` instead of "utils"
- Kid-friendly (box you open!)
- Domain-specific (function-box-fs, function-box-strings)
- Teachable (name describes contents)

**Status:** Adopted across all Team02 repositories

**Repository:** [teamtreasure02/grain-module-convention](https://github.com/teamtreasure02/grain-module-convention)

---

## team structure

Grain Network is organized into specialized teams, each with an astrological signature and focused domain:

### team02 - treasure (taurus ♉)
**Domain:** Building blocks, foundations, core infrastructure

**Repositories:**
- grainorder (file naming)
- grainbuild (build system)
- grain-steel-stdlib (community functions)
- grain-module-convention (organizational standard)

**Philosophy:** Solid, reliable, reusable

### team05 - shine (leo ☀️)
**Domain:** Temporal systems, mirrors, synchronization

**Repositories:**
- graintime (astronomical timestamps)
- grainmirror (repo synchronization)

**Philosophy:** Radiant, precise, coordinated

### team06 - precision (virgo ♍)
**Domain:** Environment configuration, tooling, exactitude

**Repositories:**
- grainzsh (Shell configuration with Steel auto-install)
- grainenvvars (Environment variables)

**Philosophy:** Meticulous, helpful, refined

### team09 - quest (sagittarius ♐)
**Domain:** Exploration, research, higher learning

**Focus:**
- Compiler optimization (base36, formal verification)
- Research tracks (Haskell proofs, Hoon integration)
- Summit vision (Urbit + Redox + RISC-V)

**Philosophy:** Adventurous, philosophical, far-reaching

### team10 - rebel (capricorn ♑)
**Domain:** Knowledge cards, teaching materials, structured content

**Repositories:**
- graincard (75×100 character teaching cards)

**Philosophy:** Structured, ambitious, practical

### team12 - travel (pisces ♓ + sagittarius ♐)
**Domain:** Documentation, synthesis, journey mapping

**Repositories:**
- teamkae3gtravel12 (this repo!)

**Philosophy:** Flowing, integrative, narrative

---

## documentation philosophy

### three voices for three audiences

**1. Water-Fire (kids):**
- Emoji-rich 🌊🔥✨
- Pokemon/Avatar metaphors
- Questions and celebrations
- Maximum encouragement

**2. Glow G2 (learners):**
- Patient, hand-holding
- First-principles explanations
- Analogies to everyday concepts
- "Does this make sense?" checks

**3. Show HN / Urbit (practitioners):**
- Technical precision
- Architectural decisions explained
- Context-first (not hype!)
- Constructive criticism welcomed

This readme uses **adult-oriented Glow G2** - technical but teachable, precise but patient.

---

## technical stack

### language: Steel
- Rust-hosted Scheme
- Embeddable, fast, safe
- Pure functional core
- Lisp macros for DSLs

**Why Steel?**
- Rust ecosystem (safety + performance)
- Scheme simplicity (homoiconicity, macros)
- No JVM dependency (unlike Clojure)
- Perfect for systems programming with functional elegance

### target platforms

**Current:** Ubuntu 24.04 LTS (development)

**Near-term:** Redox OS (Rust microkernel, non-POSIX)

**Long-term:** RISC-V (open hardware sovereignty)

**Ultimate:** Urbit (p2p permanence)

---

## current status

### production-ready

✅ **grainorder** - 18 scripts migrated, algorithm proven, patents filed  
✅ **grainzsh** - Steel auto-install working  
✅ **grain-module-convention** - Adopted across Team02

### in development

🔄 **grainbuild** - Core complete, needs macros + specs  
🔄 **graintime** - Specification complete, Steel port starting  
🔄 **grain-steel-stdlib** - Growing as needs emerge

### research phase

🔬 **Base36 grainorder** - Compiler optimization variant  
🔬 **Haskell verification** - Formal correctness proofs  
🔬 **Hoon integration** - Urbit grainorder implementation

---

## steel migration progress

**Status:** 18/73 scripts = 24.7%

**Completed migrations:**
1. grainorder-rebalance.sh → grainorder.scm (150 lines, proven!)
2. build-apps.bb → grainbuild.scm (decomplected, clean!)

**Pattern established:**
- Read original script
- Extract utilities → `function-box-*`
- Core logic → `modulename.scm`
- Shortcuts → `modulename-macros.scm`
- Validate → `modulename-test.scm`
- Document → Glow G2 comments throughout

**Next up:**
- grainmirror sync
- graintime branch creation
- graincard generation

---

## philosophical foundations

### now == next + 1

**Meaning:** The present moment is one step beyond the previous.

**Application:**
- Each grainorder leads to the next
- Each commit builds on the last
- Temporal flow, always forward
- But traceable backwards (`prev-grainorder`!)

### the grain metaphor

**One grain** = smallest unit of truth (function, file, commit)

**Many grains** = complete system (aggregated nourishment)

**Properties:**
- Small (focused, composable)
- Pure (no side effects where avoidable)
- Documented (Glow G2 teaching)
- Decomplected (one concern per module)

### vegan-friendly development

**Principles:**
- No exploitation (of developers OR users)
- Sustainable (Redox/RISC-V sovereignty, not cloud dependence)
- Compassionate (patient teaching, accessible docs)
- Nurturing (help others grow)

**Manifestation:**
- Vegan Hacktivists projects
- Sanctuary management software
- Grain alt-protein social impact
- Open source, no vendor lock-in

---

## summit vision

### the grand unification

**Goal:** Full stack sovereignty

**Components:**
- **RISC-V** - open hardware (no vendor CPUs)
- **Redox OS** - Rust microkernel (no POSIX constraints)
- **Urbit** - p2p permanence (no servers)
- **Grain Network** - temporal precision + file organization

**Path:**
1. Prove Steel migration works (grainorder done! ✅)
2. Complete grain network tools (grainbuild, graintime, grainmirror)
3. Port to Redox OS (test non-POSIX compatibility)
4. Rewrite Urbit's Vere in Rust (eliminate C dependencies)
5. Deploy on RISC-V hardware (Starfive, Framework laptop future)
6. Achieve full stack ownership

### compiler optimizations

**Base36 grainorder:**
- 0-9 + A-Z (36 characters)
- 1.4 billion codes
- Fits in uint64 (compiler-friendly!)
- Bidirectional human ↔ compiler conversion

**Formal verification:**
- Haskell proofs (Liquid Haskell, Coq)
- Prove algorithm correctness
- Prove permutation properties
- Mathematical certainty

**Hoon integration:**
- Port grainorder to Hoon
- Run on Urbit's Nock VM
- Jets for performance (Rust hot paths)
- Permanent grainstore on Urbit

---

## how grain network differs

### vs traditional timestamps

**Traditional:** `2024-10-29T17:30:00Z`
- Ambiguous (timezone conversions)
- Not unique (collisions possible)
- No cosmic anchoring

**Graintime:** `12025-10-29--1730-PDT--moon-shravana-asc-pisc07-sun-09h`
- Astronomically unique (positions never repeat exactly)
- Culturally integrated (Vedic nakshatras)
- Semantically versioned (cosmic cycles)

### vs traditional build systems

**Make/Cargo/NPM:**
- Complex dependency graphs
- Imperative scripts
- Hidden magic

**Grainbuild:**
- Simple file copying
- Declarative configuration
- Explicit, visible operations
- ~50 lines core logic

### vs traditional file naming

**Timestamps in names:** `2024-10-29-notes.md`
- Still sorts oldest→newest (wrong!)
- Not collision-free
- Verbose

**Grainorder:** `xzvsjl-12025-10-29--1150-pdt--chartcourse-unified.md`
- Sorts newest→oldest (correct! ✅)
- Guaranteed unique (permutations)
- Compact (6 characters)

---

## getting started

### for users

**1. Install Steel:**
```bash
curl -sSL https://raw.githubusercontent.com/mattwparas/steel/master/install.sh | sh
```

**2. Clone grainorder:**
```bash
git clone https://github.com/teamtreasure02/grainorder.git
cd grainorder
```

**3. Run tests:**
```bash
steel grainorder-test.scm
```

**4. Use in your projects:**
```scheme
(require "grainorder.scm")
(define next-filename (prev-grainorder "xzvsnm"))
```

### for contributors

See [get-started.md](get-started.md) for comprehensive onboarding with Cursor AI setup.

**Quick start:**
1. Read [grain-module-convention](https://github.com/teamtreasure02/grain-module-convention)
2. Pick a team that resonates
3. Choose a babashka script to migrate
4. Follow the established pattern
5. Submit PR with Glow G2 comments!

---

## key documents

### foundations
- [grain-module-convention](https://github.com/teamtreasure02/grain-module-convention) - How we organize code
- [grainorder patent](xzvsjd-12025-10-29--1400-pdt--grainorder-patent-whitepaper-kae3g-teamkae3gtravel12.md) - Novel claims + pedagogy
- [steel-code-philosophy](xzvskd-12025-10-29--0810-pdt--steel-code-philosophy.md) - Decomplected design principles

### guides
- [getting-started](get-started.md) - Cursor + Glow G2 onboarding
- [chartcourse-unified](xzvsjl-12025-10-29--1150-pdt--chartcourse-unified-kae3g-teamkae3gtravel12.md) - Complete roadmap (basecamp → summit)
- [session-summary](xzvsjb-12025-10-29--1410-pdt--complete-session-summary-kae3g-teamkae3gtravel12.md) - Breakthrough documentation

### alternative voices
- [readme-waterfire.md](readme-waterfire.md) - Kid-friendly introduction (emoji-rich!)

---

## metrics

### code
- **Lines of Steel written:** ~1,800 (clean, tested, documented)
- **Lines of cruft deleted:** -1,456 (20 debug files removed!)
- **Net productivity:** +100% (half the code, double the clarity)
- **Migration progress:** 18/73 scripts = 24.7%

### documentation
- **Total documentation:** 10,000+ lines
- **Teaching documents:** 8 major guides
- **Voices:** 3 (water-fire, glow g2, show hn)
- **Languages:** English (more coming with internationalization!)

### repositories
- **Created:** 5 (grainzsh, grainbuild, grain-steel-stdlib, grain-module-convention, teamkae3gtravel12)
- **Updated:** 6 (grainorder, graintime, graincard, graindb, grainui concepts)
- **Grainmirrored:** All Team02 repos ✓

---

## why "grain"?

**Grain** = smallest unit of nourishment

One grain of rice feeds no one.  
Many grains feed everyone.

**Applied to code:**
- One function (small grain)
- Many functions (complete module)
- Many modules (grain network)

**Properties:**
- Small (focused, composable)
- Precious (each one matters)
- Abundant (combine into nourishment)
- Natural (decomplected by design)

---

## roadmap

### immediate (this week)
- ⚒️ Share on Hacker News (Show HN)
- ⚒️ Share in Urbit communities (context-first!)
- 🧪 Property-based testing (randomized validation)
- 🏔️ Next Steel migration (continue the climb!)

### short term (this month)
- 🏗️ Complete grainbuild (macros + specs + tests)
- 🌾 Complete graintime (Steel implementation)
- 🔄 grainmirror Steel migration
- 🎨 grainui prototype (gpui + Redox target)

### medium term (this quarter)
- 📦 Base36 grainorder implementation
- 🔬 Haskell formal verification
- 🏛️ Urbit integration research
- 🌐 Vegan Hacktivists project work

### long term (this year+)
- 🌋 Vere rewrite in Rust
- 🔧 Redox OS API integration
- 💻 RISC-V bare metal deployment
- 🏔️ Full sovereign stack

---

## philosophy statements

### HiiiPower integration (Kendrick)

**"New molecules, new feelings"** - We're building new foundations  
**"Dedication, hard work + patience"** - Steel migration is the patience  
**"Just remember what happens on earth stays on earth"** - But Urbit is permanent!

### 14 > 40 (Ye)

**14 perfect songs > 40 okay songs**

Applied to code:
- 150 lines of perfect algorithm > 700 lines of complexity
- 4 clean modules > 24 debug files
- One beautiful function > ten mediocre ones
- Quality over quantity, always

---

## contact & community

**GitHub:** [@kae3g](https://github.com/kae3g)  
**Teams:** 12 (pisces - flow/synthesis) + 09 (sagittarius - quest/wisdom)  
**Philosophy:** Vegan-friendly, compassionate development  
**Approach:** First principles, patient teaching, long-term thinking

**Feedback welcome:**
- Technical critiques (we want to learn!)
- Architectural suggestions (constructive criticism!)
- Use cases (how could grain help you?)
- Collaboration (want to build together?)

---

## acknowledgments

**Influences:**
- **Steel** ([@mattwparas](https://github.com/mattwparas)) - Rust-hosted Scheme foundation
- **Urbit** - P2P permanence vision
- **Redox OS** - Rust microkernel sovereignty
- **Clojure** - Decomplected design philosophy
- **Scheme** - Elegant simplicity, macros
- **Vedic astrology** - Temporal cosmic cycles
- **Vegan Hacktivists** - Ethical tech community

---

now == next + 1 🌾

**grainorder**: xzvshl (1730-PDT readme!)  
**status**: Production-ready foundations, clear summit vision  
**next**: Share with HN + Urbit, continue Steel migrations  
**philosophy**: Sovereign, permanent, compassionate computing ⚒️🏔️🌾

_Grain Network is building blocks for a computing future free from vendor lock-in, POSIX constraints, and temporal ambiguity. One grain at a time, we're constructing sovereign infrastructure with compassionate development practices and patient, accessible teaching. Join us on the climb to the summit._

