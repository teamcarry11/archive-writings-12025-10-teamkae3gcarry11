# urbit arvo bowl state model: comparison with graindb and grainorchestrator design

**grainorder**: xzvsbg  
**graintime**: 12025-10-31--2130-pdt--moon-dhanistha--asc-canc17--sun-06h--teamtransform08  
**author**: kae3g (kj3x39, @risc.love)  
**team**: teamtransform08 (scorpio ♏ / VIII. strength)  
**type**: architectural study / state model comparison / system design  
**status**: comprehensive analysis and design specification

---

## abstract

this document studies the urbit arvo bowl state model, compares it with our graindb design, and proposes a new kubernetes replacement system called **grainorchestrator**—inspired by s6 but rewritten from scratch in steel as a system graindaemon.

the arvo bowl represents the entire system state as a pure function of event history. graindb uses event-sourced eavt tuples with time-travel queries. grainorchestrator combines supervision semantics from s6 with distributed orchestration patterns, all written in steel for the grain network.

**key questions**: how does arvo's deterministic state reconstruction compare to graindb's immutable facts? can we build a kubernetes replacement that's simpler, more reliable, and written entirely in steel? does this make sense? 🌾⚒️

---

## part 1: urbit arvo bowl state model

### what is the bowl?

the **bowl** in urbit arvo is the current state of the entire system. it's not stored directly—instead, it's computed as a pure function of the event log.

**think of it like git**: you don't store every commit's full file tree. you store commits (events), and compute the current state by replaying them. the bowl is arvo's "working directory"—computed on demand from the event history.

### core principles

**1. event sourcing**
```
current state = fold(event-history, initial-state)
```

every operation in arvo produces an event. the event log is append-only. the bowl is computed by folding events over an initial state.

**2. determinism**
```
same event sequence → same bowl (always!)
```

given the same event log, arvo always produces the same bowl. this enables:
- perfect reproducibility
- debugging by replay
- state sync across nodes
- formal verification

**3. immutability**
```
old events never change
old bowls can be recomputed
```

events are immutable. bowls are computed values, not stored data. you can recompute any historical bowl by replaying events up to that point.

**4. functional core**
```
bowl = f(event-log)
```

the bowl computation is a pure function. no side effects, no randomness, no external state. this makes it:
- testable (same input = same output)
- cacheable (memoize bowl computation)
- parallelizable (replay events in parallel)

### arvo architecture layers

```
┌─────────────────────────────────────────┐
│  applications (gall agents)            │
├─────────────────────────────────────────┤
│  arvo kernel (bowl computation)        │
│    • event processing                   │
│    • state transitions                  │
│    • functional core                   │
├─────────────────────────────────────────┤
│  vere runtime (event persistence)      │
│    • event log storage                  │
│    • nock interpreter                  │
│    • host os interface                  │
└─────────────────────────────────────────┘
```

**the bowl lives in arvo** (kernel layer). vere handles persistence and i/o.

### bowl state structure

the bowl contains:
- **ship state**: identity, network topology
- **agent state**: all running agents (gall apps)
- **kernel state**: event queue, timers, i/o handles
- **system state**: file system, network connections

**key insight**: all of this is computed from events. there's no separate "database" storing state—the state IS the computation.

### event types

arvo events include:
- **%poke**: message to an agent
- **%gift**: message from an agent
- **%tomb**: agent death/restart
- **%wake**: timer expiration
- **%doze**: timer creation

**each event transforms the bowl**:
```
bowl-after = apply-event(bowl-before, event)
```

the `apply-event` function is pure—same bowl + same event = same result.

### example: agent state transition

```hoon
::  before event
[bowl-before=%bowl
  agents=~[agent-1 agent-2]
  nous=~]

::  event: %poke to agent-1
event=%poke
target=agent-1
data="hello"

::  after event
[bowl-after=%bowl
  agents=~[agent-1-updated agent-2]
  nous=~[%poke-queued]]

::  apply-event is pure!
=bowl-after (apply-event bowl-before event)
```

**question**: can you see how this enables perfect reproducibility? replay the same events, get the same bowl! 🕰️

---

## part 2: graindb state model

### what is graindb?

graindb is an immutable database inspired by datomic/datascript, implemented in steel for redox os and kubernetes. every fact is an **eavt tuple** (entity-attribute-value-time), and the database state is computed from all facts.

**think of it like arvo**: graindb doesn't "update" records. it adds new facts. the current state is computed by selecting the newest fact for each [entity, attribute] pair.

### core principles

**1. immutable facts**
```
every change = new fact
old facts never deleted
```

"updates" in graindb are actually new facts with higher transaction ids. the old fact remains, enabling time-travel queries.

**2. four indexes**
```
eavt: entity → attribute → value → time
aevt: attribute → entity → value → time
avet: attribute → value → entity → time
vaet: value → attribute → entity → time
```

four sorted indexes make different query patterns fast. each index is a btree sorted by the tuple components.

**3. time-travel queries**
```
current state = filter(facts, max-time-per-[e,a])
historical state = filter(facts, time <= tx-id)
```

you can query any point in time by filtering facts. the database "as of" transaction 1000 includes only facts with t <= 1000.

**4. event sourcing (distributed)**
```
local db = replay-all-events(event-log)
```

in kubernetes, each pod has a local graindb. writes go to an event log (kafka). pods replay events to stay in sync.

### graindb state structure

the database contains:
- **four indexes**: eavt, aevt, avet, vaet (btrees)
- **max-tx**: current transaction id
- **schema**: attribute definitions

**key insight**: like arvo, graindb state is computed. the "database" is just a collection of indexes over immutable facts. you can recompute any historical state by filtering facts.

### transaction model

```steel
;; transaction adds new facts
(define-values (db-new tx-report)
  (transact! db-old
    '({:db/id xbdghj
       :user/name "alice"
       :user/email "alice@example.com"})))

;; db-old unchanged!
;; db-new is new value with additional facts
```

transactions are pure functions:
```
db-new = transact(db-old, tx-data)
```

same db-old + same tx-data = same db-new.

### query model

```steel
;; query current state (newest facts)
(q db
  '[:find ?email
    :where [?e :user/name "alice"]
           [?e :user/email ?email]])

;; query historical state (time-travel!)
(q (as-of db 1000)
  '[:find ?email
    :where [?e :user/name "alice"]
           [?e :user/email ?email]])
```

queries are also pure functions:
```
results = query(db, query-clauses)
```

same db + same query = same results.

**question**: does this feel similar to arvo? both compute state from immutable events/facts! 🌾

---

## part 3: comparison: arvo bowl vs graindb

### similarities (shared philosophy)

**1. event sourcing**
- **arvo**: bowl computed from event log
- **graindb**: database computed from transaction log
- **both**: state is derived, not stored

**2. immutability**
- **arvo**: events never change, bowls recomputed
- **graindb**: facts never change, queries filter by time
- **both**: history preserved forever

**3. determinism**
- **arvo**: same events → same bowl
- **graindb**: same facts → same query results
- **both**: reproducible, testable, debuggable

**4. functional core**
- **arvo**: bowl computation is pure function
- **graindb**: transactions and queries are pure functions
- **both**: no side effects in core logic

**5. time-travel**
- **arvo**: replay events to any point
- **graindb**: query any transaction id
- **both**: can see historical state

### differences (design choices)

**1. state representation**
- **arvo**: single bowl (monolithic state)
- **graindb**: four indexes (structured for queries)
- **insight**: arvo optimizes for agent execution, graindb optimizes for query patterns

**2. event granularity**
- **arvo**: coarse-grained (agent messages, system events)
- **graindb**: fine-grained (individual attribute changes)
- **insight**: arvo events are high-level, graindb facts are low-level

**3. query model**
- **arvo**: no queries (agents read bowl directly)
- **graindb**: datalog queries (pattern matching)
- **insight**: arvo is imperative (agents poke each other), graindb is declarative (queries find data)

**4. distribution model**
- **arvo**: single ship (one bowl per ship)
- **graindb**: multi-pod (each pod has local db, sync via events)
- **insight**: arvo is centralized per ship, graindb is distributed

**5. language**
- **arvo**: hoon (functional, typed)
- **graindb**: steel (scheme, dynamic)
- **insight**: different tradeoffs (hoon's types vs steel's simplicity)

### synthesis: what can we learn?

**from arvo**:
- deterministic state reconstruction enables perfect debugging
- event sourcing simplifies state management
- functional core makes testing easy
- time-travel is powerful for debugging

**from graindb**:
- fine-grained facts enable precise queries
- four indexes optimize different access patterns
- time-travel queries are built-in, not just replay
- distributed via event log (kubernetes-friendly)

**combined insight**: we can build a system that:
- uses event sourcing like arvo (deterministic state)
- stores fine-grained facts like graindb (precise queries)
- runs in steel (unified language)
- orchestrates distributed services (kubernetes replacement)

**question**: does this synthesis make sense? combine arvo's determinism with graindb's queryability, all in steel! ⚒️

---

## part 4: s6 process supervision (inspiration)

### what is s6?

s6 is a suite of programs for process supervision on unix-like systems. it provides:
- **s6-svscan**: root supervisor (scans service directories)
- **s6-supervise**: monitors one service (restarts on crash)
- **s6-rc**: service manager (dependency resolution)

**key principles**:
- **crash-only**: services exit cleanly, supervisor restarts
- **simple state**: down → up → finishing → down
- **dependency-aware**: wait for dependencies before starting
- **minimal**: ~200kb vs systemd's 1.5mb+

### s6 state model

**service states**:
```clojure
:down      ; not running
:up        ; running
:finishing ; stopping (sending sigterm)
:ready     ; running and ready (notification-fd signalled)
```

**state transitions**:
```
:down → :up         (start)
:up → :finishing    (stop, send sigterm)
:finishing → :down  (process exited)
:down → :up         (auto-restart by supervisor)
```

**supervision loop**:
```clojure
(defn supervision-tick [services]
  (mapv (fn [service]
          (if (= :down (:state service))
            (start-service service)  ; auto-restart!
            service))
        services))
```

**key insight**: s6 is crash-only. services are expected to exit. the supervisor restarts them. this makes the system resilient—crashes are normal, not exceptional.

### s6 supervision tree

```
s6-svscan (root)
    ├─ s6-supervise → service1
    ├─ s6-supervise → service2
    └─ s6-supervise → logger
```

each `s6-supervise` monitors one service. if it crashes, `s6-supervise` restarts it automatically.

**question**: can we scale this to kubernetes? multiple nodes, service dependencies, health checks, rolling updates? 🌾

---

## part 5: grainorchestrator design (kubernetes replacement)

### vision: s6-inspired distributed orchestration

**grainorchestrator** is a kubernetes replacement written entirely in steel. it combines:
- **s6 supervision semantics**: crash-only, auto-restart, dependency-aware
- **arvo event sourcing**: deterministic state from event log
- **graindb query model**: fine-grained facts, time-travel queries
- **steel implementation**: unified language, rust performance

**think of it as**: s6 scaled to clusters, with arvo's determinism and graindb's queryability, all in steel.

### core architecture

```
┌──────────────────────────────────────────────────────────┐
│              grainorchestrator cluster                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐│
│  │   node 1     │   │   node 2     │   │   node 3     ││
│  │              │   │              │   │              ││
│  │ graindaemon  │   │ graindaemon  │   │ graindaemon  ││
│  │ (steel)      │   │ (steel)      │   │ (steel)      ││
│  │              │   │              │   │              ││
│  │ • supervise  │   │ • supervise  │   │ • supervise  ││
│  │ • schedule   │   │ • schedule   │   │ • schedule   ││
│  │ • route      │   │ • route      │   │ • route      ││
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘│
│         │                  │                  │         │
│         └──────────────────┼──────────────────┘         │
│                            │                            │
│                    ┌───────▼───────┐                   │
│                    │   event log    │                   │
│                    │  (graindb)     │                   │
│                    │  (kafka/icp)   │                   │
│                    └────────────────┘                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**each node runs a graindaemon** (steel script) that:
- supervises services (like s6-supervise)
- schedules pods (like kubernetes scheduler)
- routes traffic (like kubernetes service)
- syncs state via event log (like arvo)

### state model: event-sourced supervision

**the orchestrator state is a graindb database**:

```steel
;; orchestrator state as graindb facts
(eavt 'node-1 :node/status :up 1000)
(eavt 'pod-xbdghj :pod/node 'node-1 1001)
(eavt 'pod-xbdghj :pod/status :running 1002)
(eavt 'pod-xbdghj :pod/status :crashed 1003)  ; crash event!
(eavt 'pod-xbdghj :pod/status :restarting 1004) ; auto-restart
(eavt 'pod-xbdghj :pod/status :running 1005)    ; back up!
```

**every operation produces a fact**:
- pod created → fact added
- pod crashed → fact added (old status fact still exists!)
- pod restarted → fact added
- node joined → fact added

**state is computed from facts**:
```steel
;; query: what pods are running on node-1?
(q orchestrator-db
  '[:find ?pod ?status
    :where [?pod :pod/node 'node-1]
           [?pod :pod/status ?status ?tx]
           [(max-tx ?pod) ?max-tx]
           [(= ?tx ?max-tx)]])  ; newest fact only!
```

**question**: see how this combines arvo's event sourcing with graindb's queries? every operation is a fact, state is computed! 🌾

### supervision semantics (s6-inspired)

**crash-only design**:
```steel
;; service crashed? add fact, supervisor restarts automatically
(define (handle-pod-crash pod-id)
  ;; add crash fact
  (transact! orchestrator-db
    `({:db/id ,pod-id
       :pod/status :crashed
       :pod/crash-time ,(current-time)}))
  
  ;; supervisor loop will restart it
  ;; (checks :down status, starts pod)
  )
```

**dependency resolution**:
```steel
;; start pod only if dependencies are ready
(define (start-pod-if-ready pod-id)
  (let* ([deps (get-pod-dependencies pod-id)]
         [all-ready? (every-pod-ready? deps)])
    (if all-ready?
        (transact! orchestrator-db
          `({:db/id ,pod-id
             :pod/status :starting}))
        ;; wait for dependencies
        (log "waiting for dependencies..."))))
```

**supervision loop** (like s6-svscan):
```steel
;; main supervision loop
(define (supervision-loop orchestrator-db)
  (let loop ()
    ;; 1. find crashed pods
    (let ([crashed (q orchestrator-db
                     '[:find ?pod
                       :where [?pod :pod/status :crashed]])])
      ;; 2. restart them
      (for-each restart-pod crashed))
    
    ;; 3. find pods waiting for dependencies
    (let ([waiting (q orchestrator-db
                     '[:find ?pod
                       :where [?pod :pod/status :waiting]])])
      ;; 4. start if ready
      (for-each start-pod-if-ready waiting))
    
    ;; 5. sleep and repeat
    (sleep 5)
    (loop)))
```

**question**: does this feel like s6? crash-only, auto-restart, dependency-aware, but scaled to clusters! ⚒️

### scheduling (kubernetes-like)

**scheduler selects node for pod**:
```steel
;; find best node for pod
(define (schedule-pod pod-id pod-spec)
  (let* ([required-resources (pod-spec-resources pod-spec)]
         [affinity-rules (pod-spec-affinity pod-spec)]
         [available-nodes (find-available-nodes orchestrator-db
                                                required-resources
                                                affinity-rules)]
         [selected-node (score-nodes available-nodes pod-spec)])
    
    ;; assign pod to node
    (transact! orchestrator-db
      `({:db/id ,pod-id
         :pod/node ,selected-node
         :pod/status :scheduled}))))
```

**resource tracking**:
```steel
;; track node resources
(eavt 'node-1 :node/cpu-allocated 50 1000)
(eavt 'node-1 :node/memory-allocated 1024 1001)
(eavt 'pod-xbdghj :pod/cpu-request 2 1002)
(eavt 'pod-xbdghj :pod/memory-request 512 1002)

;; query: find nodes with available cpu
(q orchestrator-db
  '[:find ?node ?available-cpu
    :where [?node :node/cpu-total ?total ?tx1]
           [(max-tx ?node :node/cpu-total) ?max-tx1]
           [(= ?tx1 ?max-tx1)]
           [?node :node/cpu-allocated ?allocated ?tx2]
           [(max-tx ?node :node/cpu-allocated) ?max-tx2]
           [(= ?tx2 ?max-tx2)]
           [(- ?total ?allocated) ?available-cpu]
           [(> ?available-cpu 0)]])
```

**question**: can you see how graindb's queries make scheduling natural? just query for available nodes! 🌾

### distribution (event log sync)

**event log for state sync**:
```steel
;; when orchestrator state changes, publish event
(define (publish-orchestrator-event event)
  (let ([event-bytes (serialize-event event)])
    ;; publish to kafka/icp event log
    (kafka-produce "grainorchestrator-events" event-bytes)))

;; each node subscribes and replays events
(define (subscribe-and-replay orchestrator-db event-log)
  (kafka-consume event-log
                 "grainorchestrator-events"
                 (lambda (event-bytes)
                   (let ([event (deserialize-event event-bytes)])
                     ;; apply event to local db
                     (set! orchestrator-db
                           (apply-event orchestrator-db event))))))
```

**eventual consistency**:
- all nodes replay same events
- local databases converge to same state
- queries are fast (local db)
- writes go to event log (async)

**question**: does this feel like arvo? events determine state, nodes replay to sync! 🕰️

### graindaemon implementation (steel)

**main daemon loop**:
```steel
#!/usr/bin/env steel
;; grainorchestrator-daemon.scm
;; system graindaemon for cluster orchestration

(define orchestrator-db (make-graindb))
(define event-log (connect-event-log))

;; supervision loop (like s6-svscan)
(define (supervision-loop)
  (let loop ()
    ;; check crashed pods, restart them
    (check-and-restart-crashed-pods orchestrator-db)
    
    ;; check dependencies, start ready pods
    (check-and-start-ready-pods orchestrator-db)
    
    ;; sleep and repeat
    (sleep 5)
    (loop)))

;; scheduler loop (like kubernetes scheduler)
(define (scheduler-loop)
  (let loop ()
    ;; find unscheduled pods
    (let ([unscheduled (q orchestrator-db
                          '[:find ?pod
                            :where [?pod :pod/status :pending]])])
      ;; schedule them
      (for-each schedule-pod unscheduled)))
    
    (sleep 10)
    (loop)))

;; event sync loop (like arvo event replay)
(define (event-sync-loop)
  (subscribe-and-replay orchestrator-db event-log))

;; main entry point
(define (main)
  ;; start supervision loop
  (spawn-thread supervision-loop)
  
  ;; start scheduler loop
  (spawn-thread scheduler-loop)
  
  ;; start event sync loop
  (spawn-thread event-sync-loop)
  
  ;; wait forever
  (sleep-forever))

(main)
```

**question**: see how this combines everything? s6 supervision + kubernetes scheduling + arvo events + graindb queries, all in steel! ⚒️🌾

---

## part 6: comparison table

| feature | urbit arvo | graindb | s6 | grainorchestrator |
|---------|------------|---------|-----|-------------------|
| **state model** | bowl (computed) | eavt facts | service states | graindb (eavt facts) |
| **event sourcing** | ✅ yes | ✅ yes | ❌ no | ✅ yes |
| **time-travel** | ✅ replay events | ✅ query any tx | ❌ no | ✅ query any tx |
| **determinism** | ✅ same events → same bowl | ✅ same facts → same query | ✅ simple state machine | ✅ same events → same state |
| **language** | hoon | steel | c | steel |
| **distribution** | single ship | multi-pod (kubernetes) | single machine | multi-node (cluster) |
| **supervision** | agent lifecycle | n/a | ✅ process supervision | ✅ pod supervision |
| **scheduling** | n/a | n/a | n/a | ✅ node selection |
| **crash-only** | agent restarts | n/a | ✅ service restarts | ✅ pod restarts |
| **dependencies** | agent subscriptions | n/a | ✅ service deps | ✅ pod deps |
| **query model** | direct bowl access | datalog queries | n/a | datalog queries |

---

## part 7: implementation roadmap

### phase 1: core graindb integration

**goal**: use graindb as orchestrator state store

```steel
;; orchestrator state schema
(define orchestrator-schema
  '{:pod/id {:db/valueType :db.type/ref
             :db/cardinality :db.cardinality/one}
    :pod/node {:db/valueType :db.type/ref
               :db/cardinality :db.cardinality/one}
    :pod/status {:db/valueType :db.type/keyword
                  :db/cardinality :db.cardinality/one}
    :pod/spec {:db/valueType :db.type/string  ; json
               :db/cardinality :db.cardinality/one}
    :node/id {:db/valueType :db.type/string
              :db/cardinality :db.cardinality/one}
    :node/status {:db/valueType :db.type/keyword
                  :db/cardinality :db.cardinality/one}})
```

**deliverable**: orchestrator state stored in graindb

### phase 2: supervision loop

**goal**: implement s6-style supervision

```steel
;; supervision semantics
(defn supervision-tick [orchestrator-db]
  ;; find crashed pods
  ;; restart them
  ;; check dependencies
  ;; start ready pods
  )
```

**deliverable**: crash-only pod supervision

### phase 3: scheduler

**goal**: implement kubernetes-style scheduling

```steel
;; scheduler selects nodes for pods
(defn schedule-pod [pod-id pod-spec orchestrator-db]
  ;; find available nodes
  ;; score nodes
  ;; assign pod to best node
  )
```

**deliverable**: pod scheduling with resource tracking

### phase 4: event log sync

**goal**: distributed state via event log

```steel
;; publish orchestrator events
(defn publish-event [event event-log]
  ;; serialize event
  ;; publish to kafka/icp
  )

;; subscribe and replay
(defn subscribe-and-replay [orchestrator-db event-log]
  ;; consume events
  ;; apply to local db
  )
```

**deliverable**: multi-node orchestration with eventual consistency

### phase 5: production features

**goal**: production-ready features

- health checks
- rolling updates
- service discovery
- load balancing
- resource quotas
- pod security policies

**deliverable**: complete kubernetes replacement

---

## conclusion: synthesis of arvo, graindb, and s6

**grainorchestrator** combines:

1. **arvo's determinism**: state computed from events, perfect reproducibility
2. **graindb's queryability**: fine-grained facts, time-travel queries
3. **s6's supervision**: crash-only, auto-restart, dependency-aware
4. **steel's simplicity**: unified language, rust performance

**the result**: a kubernetes replacement that's:
- simpler (s6 semantics, not complex apis)
- more reliable (crash-only, deterministic state)
- more debuggable (time-travel queries, event replay)
- unified (all steel, no yaml/json config hell)

**question**: does this vision make sense? combine the best of arvo, graindb, and s6 into a modern orchestration system! 🌾⚒️🕰️

---

**copyright © 3x39**  
**authors**: kae3g (kj3x39, @risc.love)  
**status**: design specification - ready for implementation  
**now == next + 1 🌾⚒️🕰️**

