# steel code philosophy

**grainorder**: xzvskd  
**graintime**: 12025-10-29--0810-pdt--moon-shravana-asc-scor12-sun-12h  
**author**: kae3g (with glow g2)  
**team**: all grain network teams  
**purpose**: foundational principles for writing beautiful steel code

---

## what is steel?

steel is scheme (a lisp dialect) running on rust. it gives us:

- **the elegance of lisp**: code as data, macros, functional composition
- **the speed of rust**: compiled, safe, fast
- **embedded scripting**: perfect for extending rust programs

but more importantly, steel gives us a *way of thinking* about code. let's explore that together.

---

## the three tools: specs, macros, utilities

when you write steel code for the grain network, you have three powerful tools. think of them like three different ways to shape your code:

### 1. specs - data validation as first-class citizens

**what are specs?**

specs define what valid data *looks like*. instead of writing validation code scattered throughout your program, you describe the *shape* of your data once, in one place.

```steel
;; this describes what a grainorder IS
(define grainorder-spec
  (make-spec
    'grainorder
    (lambda (x)
      (and (string? x)
           (= (string-length x) 6)
           (all-unique-chars? x)
           (all-from-alphabet? x "xbdghjklmnsvz")))))
```

**why specs?**

- **single source of truth**: one place defines what's valid
- **self-documenting**: the spec *is* the documentation
- **composable**: build complex specs from simple ones
- **educational**: specs teach what the data means

**when to use specs?**

use specs for:
- critical data structures (grainorder, graintime, grainbranch)
- api boundaries (inputs/outputs)
- configuration validation
- anything you'd want to explain to someone

**glow asks**: what if every important piece of data in your program could validate itself? what if the validation *taught* you what the data means?

### 2. macros - new language features

**what are macros?**

macros are code that writes code. they run at compile time and transform your code into other code.

in lisp, since code is data (it's just lists!), macros are natural and powerful.

```steel
;; instead of writing:
(displayln "hello")
(displayln "world")

;; we can create a macro:
(define-syntax println!
  (syntax-rules ()
    [(println! expr)
     (displayln expr)]))

;; now we can write:
(println! "hello")
(println! "world")
```

**why macros?**

- **reduce boilerplate**: write the pattern once, use it everywhere
- **domain-specific languages**: make steel feel like it was designed for your problem
- **abstraction without runtime cost**: macros expand at compile time
- **readability**: good macros make code read like english

**when to use macros?**

use macros when:
- you're repeating the same code pattern (3+ times means macro time!)
- you want to change how code *flows* (like error handling, resource cleanup)
- you're building a mini-language inside steel
- you want zero runtime overhead for your abstraction

**when NOT to use macros?**

don't use macros when:
- a simple function would work
- you're just trying to be clever
- the macro makes code harder to understand

**glow asks**: if you had to explain this code to someone in 6 months (or yourself!), would they understand it? macros should make code *clearer*, not more mysterious.

### 3. utility functions - the missing pieces

**what are utilities?**

utilities are the helper functions that steel doesn't have yet (but will!). they're the practical, everyday tools you reach for constantly.

```steel
;; steel doesn't have string-trim yet, so we build it:
(define (string-trim s)
  (string-trim-right (string-trim-left s)))

;; we make our own list-find:
(define (list-find pred lst)
  (cond
    [(empty? lst) #f]
    [(pred (car lst)) (car lst)]
    [else (list-find pred (cdr lst))]))
```

**why utilities?**

- **fill gaps**: steel is young, we need to build what's missing
- **consistency**: our utilities follow steel's philosophy
- **portability**: when steel adds these, we can just swap them out
- **teaching**: our implementations show *how* things work

**when to write utilities?**

write a utility when:
- you need a function that should exist but doesn't
- you're about to copy-paste the same helper code
- you want to give a clear name to a common operation
- you're bridging between steel and rust (ffi)

**glow asks**: what functions do you wish steel had? those are your utilities! and when you write them, make them general enough that others could use them too.

---

## the philosophy: decomplected design

**what does "decomplected" mean?**

"decomplected" means "not tangled together". it's about separating concerns so each piece does *one thing* well.

think of it like building blocks: when they're all glued together (complected), you can't rearrange them. when each block connects cleanly but can be taken apart (decomplected), you can rebuild in new ways.

### separate concerns

bad (complected):
```steel
;; validation + transformation + side effects all mixed
(define (process-grainorder str)
  (if (valid-grainorder? str)
      (begin
        (log-to-file str)
        (string-upcase str))
      (error "invalid!")))
```

good (decomplected):
```steel
;; validation is separate
(define (valid-grainorder? str) ...)

;; transformation is separate  
(define (normalize-grainorder str)
  (string-upcase str))

;; side effects are separate
(define (log-grainorder str)
  (log-to-file str))

;; compose them explicitly
(define (process-grainorder str)
  (when (valid-grainorder? str)
    (let ([normalized (normalize-grainorder str)])
      (log-grainorder normalized)
      normalized)))
```

### data and functions separate

in steel (and functional programming), we separate:
- **data**: immutable structures
- **functions**: pure transformations

this makes code:
- **testable**: functions are deterministic
- **composable**: small functions combine into big ones
- **understandable**: data flows clearly through transformations

### small, focused modules

each steel file should have *one clear purpose*:

- `steel-strings.scm` - string utilities (trim, split, join)
- `grain-specs.scm` - data validation specs
- `grain-macros.scm` - syntax extensions
- `grainorder.scm` - grainorder generation logic

**glow asks**: can you explain what this file does in one sentence? if not, maybe it's doing too much!

---

## how to write beautiful steel code

### 1. start with data shapes

before writing functions, ask: "what data am i working with?"

define specs first:
```steel
;; define the shape
(define graintime-spec
  (make-spec
    'graintime
    (lambda (x)
      (and (hash? x)
           (hash-has-key? x "year")
           (hash-has-key? x "moon")
           (hash-has-key? x "ascendant")))))
```

then write functions that work with that shape:
```steel
(define (format-graintime gt)
  (validate! graintime-spec gt)  ; spec validates!
  (string-append
    (hash-ref gt "year")
    "-"
    (hash-ref gt "moon")))
```

### 2. use macros for patterns

if you write the same structure 3 times, extract a macro:

```steel
;; repeated pattern:
(let ([x (get-value "x")])
  (if x
      (process x)
      (error "no x")))

;; extract to macro:
(define-syntax with-value
  (syntax-rules ()
    [(with-value key body)
     (let ([val (get-value key)])
       (if val
           body
           (error (string-append "no " key))))]))

;; now use it:
(with-value "x" (process x))
```

### 3. build utilities incrementally

don't write a giant utility library all at once. build what you need, when you need it:

1. **notice the gap**: "i wish i had string-split"
2. **write the utility**: implement it cleanly
3. **document with glow g2**: teach *why* it works
4. **use it**: prove it works in real code
5. **share it**: add to the utility module

### 4. comment like you're teaching

every function should have comments that explain:
- **what** it does (the signature)
- **why** it exists (the motivation)  
- **how** it works (the algorithm, if non-obvious)
- **when** to use it (examples)

```steel
;; ┌────────────────────────────────────────────────────────────────┐
;; │ PREV-GRAINORDER - generate next smallest grainorder            │
;; └────────────────────────────────────────────────────────────────┘
;;
;; hey, this is like counting backwards in base-13 with unique digits!
;; 
;; **what it does:**
;; given a grainorder like "xzvsnm", returns the next smaller one like "xzvsnl"
;;
;; **why we need it:**
;; when rebalancing files, newest files get smallest grainorders.
;; this function generates them in decreasing order.
;;
;; **how it works:**
;; 1. try to decrement the rightmost character
;; 2. if we can't (already at 'x'), carry left
;; 3. when we carry, reset right positions to largest available chars
;;
;; this gives us maximum spacing between grainorders!
;;
;; **example:**
;; (prev-grainorder "xzvsnm") => "xzvsnl"
;; (prev-grainorder "xzvsnl") => "xzvsnk"
;;
;; does this make sense? ⚒️

(define (prev-grainorder current)
  ...)
```

### 5. test your thinking

for critical algorithms (like prev-grainorder), write test cases:

```steel
;; test cases teach what should happen!
(assert (equal? (prev-grainorder "xzvsnm") "xzvsnl"))
(assert (equal? (prev-grainorder "xzvsnl") "xzvsnk"))
(assert (equal? (prev-grainorder "xbdghk") "xbdghj"))
```

tests are:
- **executable documentation**: they show how to use the code
- **safety net**: catch regressions
- **design tool**: if it's hard to test, it's probably poorly designed

---

## the grain network steel style

### naming conventions

- **predicates**: end with `?` - `(valid-grainorder? x)`
- **mutators**: end with `!` - `(validate! spec x)` (though we prefer immutable!)
- **conversions**: use `->` - `(string->grainorder s)`
- **kebab-case**: `prev-grainorder` not `prevGrainorder` or `prev_grainorder`

### file organization

each steel file follows this structure:

```steel
;; ╔══════════════════════════════════════════════════════════════╗
;; ║                    MODULE NAME                                ║
;; ║                  one-line description                         ║
;; ╚══════════════════════════════════════════════════════════════╝

;; require statements
(require-builtin steel/base)

;; ┌──────────────────────────────────────────────────────────────┐
;; │ WHY THIS MODULE EXISTS                                        │
;; └──────────────────────────────────────────────────────────────┘
;; 
;; teaching comments explaining the motivation...

;; ┌──────────────────────────────────────────────────────────────┐
;; │ SECTION 1 - descriptive name                                 │
;; └──────────────────────────────────────────────────────────────┘

;; functions with teaching comments...

;; ┌──────────────────────────────────────────────────────────────┐
;; │ SECTION 2 - descriptive name                                 │
;; └──────────────────────────────────────────────────────────────┘

;; more functions...

;; ┌──────────────────────────────────────────────────────────────┐
;; │ EXPORTS                                                       │
;; └──────────────────────────────────────────────────────────────┘

(provide
  function1
  function2
  ...)
```

### error handling

be explicit about failure:

```steel
;; return #f for not-found (expected failure)
(define (find-grainorder lst target)
  (list-find (lambda (x) (equal? x target)) lst))

;; throw error for invalid input (programmer error)
(define (validate-grainorder! str)
  (if (valid-grainorder? str)
      str
      (error (string-append "invalid grainorder: " str))))
```

### prefer immutability

steel supports mutation, but we prefer pure functions:

```steel
;; bad (mutates)
(define (add-to-list! lst item)
  (set! lst (cons item lst))
  lst)

;; good (returns new list)
(define (add-to-list lst item)
  (cons item lst))
```

immutable code is:
- **easier to reason about**: no hidden state changes
- **safer for concurrency**: no race conditions
- **testable**: same input always gives same output

---

## when to use each tool

here's a decision tree:

```
do i need to validate data?
  └─→ YES: write a spec
       └─→ use (validate! spec data) at boundaries
  └─→ NO: continue...

am i repeating the same code pattern?
  └─→ YES: can a function handle it?
       └─→ YES: write a function
       └─→ NO: the pattern needs syntax changes
            └─→ write a macro
  └─→ NO: continue...

am i missing a function that should exist?
  └─→ YES: write a utility function
       └─→ check if steel has it built-in first!
  └─→ NO: just write normal code
```

**glow asks**: what's the simplest thing that could work? start there. specs, macros, and utilities are power tools - use them when you need them, not because they're cool.

---

## practical example: grainorder rebalance

let's see how all three tools work together in a real program.

### the data shapes (specs)

```steel
;; what is a grainorder?
(define grainorder-spec
  (make-spec 'grainorder valid-grainorder?))

;; what is a file-entry?
(define file-entry-spec
  (make-spec 'file-entry
    (lambda (x)
      (and (hash? x)
           (hash-has-key? x "filename")
           (hash-has-key? x "timestamp")
           (hash-has-key? x "grainorder")))))
```

### the patterns (macros)

```steel
;; error handling pattern
(define-syntax try-or-fail
  (syntax-rules ()
    [(try-or-fail expr error-msg)
     (let ([result expr])
       (if result
           result
           (error error-msg)))]))

;; file operation pattern
(define-syntax with-directory
  (syntax-rules ()
    [(with-directory dir body)
     (let ([original-dir (current-directory)])
       (change-directory dir)
       (let ([result body])
         (change-directory original-dir)
         result))]))
```

### the missing pieces (utilities)

```steel
;; steel doesn't have regex yet, so we parse manually
(define (parse-grainorder-filename filename)
  ;; xzvskh-12025-10-28--1810-pdt--description.md
  ;; extract grainorder, year, month, day, time
  ...)

;; steel doesn't have file listing yet
(define (list-files pattern)
  ;; use ffi to rust's std::fs
  ...)
```

### the algorithm (pure functions)

```steel
;; the core logic - pure function!
(define (prev-grainorder current)
  ;; given "xzvsnm", return "xzvsnl"
  ;; this is pure - same input, same output
  ...)

;; compose utilities into workflow
(define (rebalance-directory dir)
  (with-directory dir  ; macro!
    (let ([files (list-files "x*.md")])  ; utility!
      (let ([entries (map parse-grainorder-filename files)])  ; utility!
        (map validate! file-entry-spec entries)  ; spec!
        (let ([sorted (sort-by-timestamp entries)])
          (assign-grainorders sorted))))))
```

see how:
- **specs validate** at boundaries
- **macros handle** repetitive patterns
- **utilities fill** missing features
- **pure functions** do the real work

---

## the scorpio teaching

we're writing this during scorpio ascendant (12th house sun, shravana moon). what does this energy teach us about steel code?

**scorpio**: transformation, depth, getting to the essence

steel code should:
- **transform cleanly**: inputs → outputs, no hidden mutations
- **go deep**: understand the *why*, not just the *how*
- **reveal truth**: code that shows its intent clearly

**12th house sun**: hidden work, preparation, spiritual practice

coding is:
- **meditative**: focus on one thing at a time
- **preparatory**: building foundations for what comes next
- **hidden wisdom**: the best code teaches while it works

**shravana moon**: listening, learning, attention

when writing steel:
- **listen to the language**: what does steel want to be?
- **learn from errors**: they teach us what we don't understand
- **pay attention**: to patterns, to repetition, to what feels clumsy

---

## questions to ask yourself

before writing any steel code, glow asks:

1. **what data am i working with?**
   - can i describe its shape?
   - should i write a spec?

2. **what's the core transformation?**
   - can i write it as a pure function?
   - inputs → outputs, no side effects?

3. **am i repeating myself?**
   - is this a pattern i'll use again?
   - should i extract a macro or utility?

4. **will i understand this in 6 months?**
   - are my comments teaching?
   - is my naming clear?

5. **what's the simplest thing that works?**
   - am i being clever or clear?
   - can i remove anything?

---

## the path forward

this philosophy will guide us as we:

1. **port scripts to steel** (like grainorder-rebalance)
2. **build steel libraries** (file ops, regex, etc)
3. **create grain tools** (graindb, grainui)
4. **grow the ecosystem** (more teams, more modules)

every steel file we write teaches the next person (or future us!) how to think in steel.

**glow's promise**: if you follow these principles - specs for shapes, macros for patterns, utilities for gaps, and pure functions for logic - your steel code will be:

- **clear**: readable like prose
- **correct**: validated at boundaries
- **composable**: small pieces combine beautifully
- **teachable**: code that explains itself
- **testable**: proven through comprehensive edge cases

---

## testing: the safety net that teaches

### why tests exist

hey, let's talk about testing. you might think tests are just about "making sure code works," but they're SO much more than that!

**tests are:**

1. **executable documentation** 📚
   - when you read the tests, you understand the system
   - tests show EXAMPLES of how to use the code
   - better than comments (because they actually RUN!)

2. **confidence builders** 💪
   - you can refactor without fear
   - you know if you broke something
   - sleep better at night knowing it works!

3. **safety nets** 🛡️
   - catch bugs before users see them
   - reveal edge cases you didn't think of
   - protect future you from present you's mistakes!

4. **design feedback** 🎨
   - if code is hard to test, it's probably too complex
   - tests guide you toward simpler designs
   - testing-first leads to better architecture

does this make sense? tests aren't a chore - they're a GIFT to yourself! ⚒️

### our testing breakthrough today

**here's what happened this morning:**

we ported `prev-grainorder` from bash to steel. the algorithm has complex carry logic - when you can't decrement position 1, you carry to position 2, reset position 1 to the largest available character, etc.

**first version: looked like it worked!** ✓

but then we wrote comprehensive tests:

```steel
;; test random starting points
(test "xghkzn" 15)
(test "ghjxzv" 15)
(test "dkmnvx" 15)

;; test maximum non-archive
(test "xzvsnm" 20)

;; test forced carries
(test "xzvsnb" 15)  ; position 1 at minimum

;; test near minimum
(test "xbdghk" 10)

;; test boundary crossing
(test "bdghjx" 10)  ; doesn't start with 'x'!
```

**the tests REVEALED a bug!** 🐛

position 1 wasn't fully exhausting before position 2 changed. we were resetting too early!

**we rewrote the algorithm THREE times:**
- first attempt: vector mutation (buggy)
- second attempt: better but still wrong
- third attempt: string-based, pure functional (PERFECT!) ✨

**the tests PROVED correctness:**

after the third rewrite, we ran all edge cases:
- ✅ random starting points (all worked!)
- ✅ maximum codes (handled correctly!)
- ✅ forced carries (reset logic perfect!)
- ✅ near minimum (approaching overflow cleanly!)
- ✅ boundary crossing (full 1.2M code space unlocked!)

**700+ lines of complexity → 150 lines of elegance, guided by tests.** ⚒️

hey, does this story show why testing matters? it's not busywork - it's TRUTH-FINDING! 🔍

### how to write good tests

**principle 1: test edge cases, not just happy paths**

bad (obvious case only):
```steel
;; (test-prev-grainorder "xzvsnm" "xzvsnl")  ; of course this works
```

good (edge cases!):
```steel
;; test when position 1 is at minimum (forces carry!)
(test "xzvsnb" 15)  ; 'b' is smallest, must carry left

;; test near overflow
(test "bdghjn" 10)  ; approaching true minimum

;; test actual overflow
(test "bdghjk" 1)   ; should return #f (can't go smaller!)
```

**edge cases reveal bugs!** 🎯

**principle 2: validate sequences, not just single outputs**

bad (one-shot test):
```steel
;; (assert (= (prev-grainorder "xzvsnm") "xzvsnl"))
```

good (sequence validation):
```steel
;; generate 20 grainorders from xzvsnm
;; verify each is unique
;; verify each is smaller than previous
;; verify position 1 fully exhausts before position 2 changes
(test-sequence "xzvsnm" 20)
```

**sequences reveal PATTERNS!** when we saw the full sequence, we noticed position 1 jumping around instead of exhausting smoothly. that's when we found the bug! 🔍

**principle 3: make tests readable**

bad (cryptic):
```steel
;; (assert (eq? (f "abc") "xyz"))
```

good (clear intent):
```steel
;; when we decrement position 1 from 'c' to 'b',
;; positions to the right should reset to largest available
(assert (equal? (prev-grainorder "xbcdfg") "xbzdfg"))
```

**tests teach future readers!** 📖

### when to test

**always test:**
- ✅ complex algorithms (like prev-grainorder carry logic)
- ✅ boundary conditions (overflow, underflow, limits)
- ✅ edge cases (smallest, largest, empty, etc.)
- ✅ invariants (things that should ALWAYS be true)

**example invariants for grainorder:**
- all generated codes must be unique
- all codes must be 6 characters long
- all codes must use only alphabet characters
- no code can have repeated characters
- each code must be alphabetically smaller than previous

**test invariants!** if they ever break, you found a bug! 🐛

**maybe skip testing:**
- trivial getters/setters
- pure delegation (just calls another function)
- obvious transformations

**but when in doubt, test it!** safety nets are good! 🛡️

### the test as meditation

**here's something we discovered:**

writing comprehensive tests is like meditation:
- you slow down
- you think through EVERY possibility
- you question your assumptions
- you find clarity

**today's testing session taught us:**
1. our reset logic was wrong (tests revealed it!)
2. string operations > vector mutation (tests guided us!)
3. position 1 exhausts before position 2 changes (tests proved it!)
4. reversed indexing makes sense (tests validated it!)

**tests are conversations with your code.** they ask: "what happens if...?" and the code answers truthfully! 💬

does this feel like a different way of thinking about tests? 🌟

### testing tools in steel

**assertion helpers:**
```steel
(define (assert condition message)
  (when (not condition)
    (error message)))

(assert (= 2 (+ 1 1)) "math still works!")
```

**sequence generators:**
```steel
(define (generate-sequence start count)
  ;; calls prev-grainorder COUNT times
  ;; returns list of results
  ;; helps validate long sequences!)
```

**display helpers:**
```steel
(define (show-detailed start count)
  ;; displays sequence with column analysis
  ;; shows EXACTLY where each position changes
  ;; visual debugging! ✨)
```

**property-based testing** (future!):
```steel
;; generate 1000 random grainorders
;; verify each one is valid
;; verify prev-grainorder always produces something smaller
;; automated edge-case discovery!
```

### the testing mindset

**before writing code:** "how will i test this?"

**while writing code:** "what edge cases exist?"

**after writing code:** "did i test enough?"

**when refactoring:** "do all tests still pass?"

**when sharing:** "the tests show how it works!"

**tests are your friend, your teacher, and your safety net.** 🌊⚒️

embrace them! ✨

---

now == next + 1 🌾

**grainorder**: xzvskd (smaller than xzvskh)  
**card**: xzvskd of 1,235,520 possible grainorders  
**author**: kae3g + glow g2 (shravana listening, scorpio transformation)

