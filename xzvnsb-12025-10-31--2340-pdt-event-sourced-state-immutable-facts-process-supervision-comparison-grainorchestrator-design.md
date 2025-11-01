# event-sourced state, immutable facts, and process supervision: design comparison for grainorchestrator

**grainorder**: xzvnsb  
**graintime**: 12025-10-31--2340-pdt--moon-dhanistha--asc-canc17--sun-06h--teamtransform08  
**author**: kae3g (kj3x39, @risc.love)  
**team**: teamtransform08 (scorpio ♏ / VIII. strength)  
**type**: architectural study / state model comparison / system design  
**status**: comprehensive analysis and design specification

---

## abstract

this document explores three fundamental approaches to managing system state: event-sourced state computation, immutable fact databases, and process supervision. we compare these patterns and propose how **grainorchestrator** combines them into a unified orchestration system written entirely in steel.

**key questions**: how do we represent state that never loses history? what makes supervision reliable? can we build a system that combines deterministic state reconstruction with powerful queries? does this make sense? 🌾⚒️

---

## part 1: event-sourced state computation

### what is event sourcing?

event sourcing means storing all changes as events, then computing current state by replaying those events. the state itself is never stored directly—it's always computed on demand.

**think of it like git**: you don't store every commit's full file tree. you store commits (events), and compute the current state by replaying them. the working directory is computed from the commit history.

### core principles

**1. state is computed, not stored**
```
current state = fold(event-history, initial-state)
```

every operation produces an event. the event log is append-only. the current state is computed by folding events over an initial state. why? because this preserves complete history. you can always recompute any point in time.

**2. determinism**
```
same event sequence → same state (always!)
```

given the same event log, the computation always produces the same state. this enables:
- perfect reproducibility (same inputs, same outputs)
- debugging by replay (replay events to see what happened)
- state sync across nodes (share events, compute state locally)
- formal verification (prove properties about the computation)

**3. immutability**
```
old events never change
old states can be recomputed
```

events are immutable. state is a computed value, not stored data. you can recompute any historical state by replaying events up to that point. why immutability? because it eliminates whole classes of bugs. you can't accidentally modify history.

**4. functional core**
```
state = f(event-wog)
```

the state computation is a pure function. no side effects, no randomness, no external state. this makes it:
- testable (same input = same output, always)
- cacheable (memoize state computation if needed)
- parallelizable (replay events in parallel if safe)

**question**: can you see how this enables perfect reproducibility? replay the same events, get the same state! 🕰️

### example: state transition

```steel
;; before event
(define state-before
  '((service "web" :status :running)
    (service "db" :status :running)))

;; event: web service crashed
(define event
  '(:type :service-crashed
    :service "web"
    :timestamp 1234567890))

;; after event
(define state-after
  (apply-event state-before event))
;; → '((service "web" :status :crashed)
;;     (service "db" :status :running))

;; apply-event is pure!
;; same state-before + same event = same state-after
```

**question**: why is this powerful? because you can replay events to debug, or to sync state across machines! 🌾

---

## part 2: immutable fact databases

### what is an immutable fact database?

an immutable fact database stores facts (not records) and computes current state by selecting the newest fact for each entity-attribute pair. facts are never deleted or modified—new facts replace old ones conceptually, but old facts remain.

**think of it like event sourcing**: the database doesn't "update" records. it adds new facts. the current state is computed by selecting the newest fact for each [entity, attribute] pair.

### core principles

**1. immutable facts**
```
every change = new fact
old facts never deleted
```

"updates" in an immutable database are actually new facts with higher transaction ids. the old fact remains, enabling time-travel queries. why keep old facts? because history is valuable. you can query "what was the state at transaction 1000?" by filtering facts.

**2. four indexes**
```
eavt: entity → attribute → value → time
aevt: attribute → entity → value → time
avet: attribute → value → entity → time
vaet: value → attribute → entity → time
```

four sorted indexes make different query patterns fast. each index is a btree sorted by the tuple components. why four indexes? because queries come in different shapes. sometimes you know the entity, sometimes the attribute, sometimes the value. having four indexes means there's always a fast path.

**3. time-travel queries**
```
current state = filter(facts, max-time-per-[e,a])
historical state = filter(facts, time <= tx-id)
```

you can query any point in time by filtering facts. the database "as of" transaction 1000 includes only facts with t <= 1000. why is this powerful? because debugging becomes time-travel. "what was the state when the bug happened?" query that transaction id.

**4. event sourcing (distributed)**
```
local db = replay-all-events(event-log)
```

in a distributed system, each node has a local database. writes go to an event log. nodes replay events to stay in sync. why this pattern? because it gives you both local speed (queries are local) and global consistency (events sync eventually).

### fact database state structure

the database contains:
- **four indexes**: eavt, aevt, avet, vaet (btrees)
- **max-tx**: current transaction id
- **schema**: attribute definitions

**key insight**: like event sourcing, the state is computed. the "database" is just a collection of indexes over immutable facts. you can recompute any historical state by filtering facts.

### transaction model

```steel
;; transaction adds new facts
(define-values (db-new tx-report)
  (transact! db-old
    '({:db/id xbdghj
       :service/name "web"
       :service/status :running})))

;; db-old unchanged!
;; db-new is new value with additional facts
```

transactions are pure functions:
```
db-new = transact(db-old, tx-data)
```

same db-old + same tx-data = same db-new. why pure functions? because it makes testing and reasoning easier. you can test transactions in isolation.

### query model

```steel
;; query current state (newest facts)
(q db
  '[:find ?status
    :where [?e :service/name "web"]
           [?e :service/status ?status]])

;; query historical state (time-travel!)
(q (as-of db 1000)
  '[:find ?status
    :where [?e :service/name "web"]
           [?e :service/status ?status]])
```

queries are also pure functions:
```
results = query(db, query-clauses)
```

same db + same query = same results. why pure queries? because it means caching works perfectly, and results are deterministic.

**question**: does this feel similar to event sourcing? both compute state from immutable events/facts! 🌾

---

## part 3: process supervision

### what is process supervision?

process supervision means monitoring processes and automatically restarting them when they crash. the supervisor watches processes, detects failures, and restarts them according to policy.

**think of it like a shepherd**: the supervisor watches the flock (processes). if one dies, the shepherd brings it back to life. the flock keeps running even when individual members fail.

### core principles

**1. crash-only design**
```
crashes are normal, not exceptional
supervisor always restarts
```

services are expected to exit. the supervisor restarts them. this makes the system resilient—crashes are normal, not exceptional. why crash-only? because it simplifies error handling. you don't need complex recovery logic—just restart.

**2. simple state machine**
```
:down → :up → :finishing → :down
```

process states are simple: down, up, finishing. state transitions are clear. why simple? because complexity breeds bugs. a simple state machine is easier to reason about and debug.

**3. dependency-aware**
```
start service only if dependencies ready
```

services can depend on other services. the supervisor waits for dependencies before starting. why dependencies? because services often need other services to be ready. the supervisor handles this automatically.

**4. minimal overhead**
```
supervisor is lightweight
watches many processes efficiently
```

the supervisor itself is small and fast. it can watch many processes without significant overhead. why minimal? because you want supervision, not bloat. the supervisor should be invisible except when something crashes.

### supervision state model

**service states**:
```steel
:down      ; not running
:up        ; running
:finishing ; stopping (sending signal)
:ready     ; running and ready (health check passed)
```

**state transitions**:
```
:down → :up         (start)
:up → :finishing    (stop, send signal)
:finishing → :down  (process exited)
:down → :up         (auto-restart by supervisor)
```

**supervision loop**:
```steel
(define (supervision-tick services)
  (map (lambda (service)
         (if (equal? (service-state service) :down)
             (start-service service)  ; auto-restart!
             service))
       services))
```

**key insight**: supervision is crash-only. processes are expected to exit. the supervisor restarts them. this makes the system resilient—crashes are normal, not exceptional.

**question**: can we scale this to clusters? multiple nodes, service dependencies, health checks, rolling updates? 🌾

---

## part 4: comparison and synthesis

### similarities (shared philosophy)

**1. event sourcing**
- **event-sourced state**: state computed from event log
- **immutable facts**: database computed from transaction log
- **both**: state is derived, not stored

**2. immutability**
- **event-sourced state**: events never change, state recomputed
- **immutable facts**: facts never change, queries filter by time
- **both**: history preserved forever

**3. determinism**
- **event-sourced state**: same events → same state
- **immutable facts**: same facts → same query results
- **both**: reproducible, testable, debuggable

**4. functional core**
- **event-sourced state**: state computation is pure function
- **immutable facts**: transactions and queries are pure functions
- **both**: no side effects in core logic

**5. time-travel**
- **event-sourced state**: replay events to any point
- **immutable facts**: query any transaction id
- **both**: can see historical state

### differences (design choices)

**1. state representation**
- **event-sourced state**: single state value (monolithic)
- **immutable facts**: four indexes (structured for queries)
- **insight**: event sourcing optimizes for execution, facts optimize for query patterns

**2. event granularity**
- **event-sourced state**: coarse-grained (service messages, system events)
- **immutable facts**: fine-grained (individual attribute changes)
- **insight**: event sourcing events are high-level, facts are low-level

**3. query model**
- **event-sourced state**: no queries (agents read state directly)
- **immutable facts**: pattern matching queries (datalog)
- **insight**: event sourcing is imperative (agents operate on state), facts are declarative (queries find data)

**4. distribution model**
- **event-sourced state**: single node (one state per node)
- **immutable facts**: multi-node (each node has local db, sync via events)
- **insight**: event sourcing is centralized per node, facts are distributed

### synthesis: what can we learn?

**from event-sourced state**:
- deterministic state reconstruction enables perfect debugging
- event sourcing simplifies state management
- functional core makes testing easy
- time-travel is powerful for debugging

**from immutable facts**:
- fine-grained facts enable precise queries
- four indexes optimize different access patterns
- time-travel queries are built-in, not just replay
- distributed via event log (cluster-friendly)

**from process supervision**:
- crash-only design makes systems resilient
- simple state machines are easier to reason about
- dependency awareness handles service relationships
- minimal overhead means supervision scales

**combined insight**: we can build a system that:
- uses event sourcing like event-sourced state (deterministic state)
- stores fine-grained facts like immutable facts (precise queries)
- supervises processes like supervision (crash-only, auto-restart)
- runs in steel (unified language)
- orchestrates distributed services (cluster management)

**question**: does this synthesis make sense? combine deterministic state reconstruction with powerful queries and crash-only supervision, all in steel! ⚒️

---

## part 5: grainorchestrator design

### vision: unified orchestration system

**grainorchestrator** is a cluster orchestration system written entirely in steel. it combines:
- **event-sourced state**: deterministic state from event log
- **immutable facts**: fine-grained facts, time-travel queries
- **process supervision**: crash-only, auto-restart, dependency-aware
- **steel implementation**: unified language, rust performance

**think of it as**: supervision scaled to clusters, with deterministic state computation and powerful queries, all in steel.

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
│                    └────────────────┘                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**each node runs a graindaemon** (steel script) that:
- supervises services (like supervision)
- schedules workloads (like cluster schedulers)
- routes traffic (like service mesh)
- syncs state via event log (like event sourcing)

### state model: event-sourced facts

**the orchestrator state is a graindb database**:

```steel
;; orchestrator state as graindb facts
(eavt 'node-1 :node/status :up 1000)
(eavt 'service-xbdghj :service/node 'node-1 1001)
(eavt 'service-xbdghj :service/status :running 1002)
(eavt 'service-xbdghj :service/status :crashed 1003)  ; crash event!
(eavt 'service-xbdghj :service/status :restarting 1004) ; auto-restart
(eavt 'service-xbdghj :service/status :running 1005)    ; back up!
```

**every operation produces a fact**:
- service created → fact added
- service crashed → fact added (old status fact still exists!)
- service restarted → fact added
- node joined → fact added

**state is computed from facts**:
```steel
;; query: what services are running on node-1?
(q orchestrator-db
  '[:find ?service ?status
    :where [?service :service/node 'node-1]
           [?service :service/status ?status ?tx]
           [(max-tx ?service) ?max-tx]
           [(= ?tx ?max-tx)]])  ; newest fact only!
```

**question**: see how this combines event sourcing with fact queries? every operation is a fact, state is computed! 🌾

### supervision semantics (crash-only)

**crash-only design**:
```steel
;; service crashed? add fact, supervisor restarts automatically
(define (handle-service-crash service-id)
  ;; add crash fact
  (transact! orchestrator-db
    `({:db/id ,service-id
       :service/status :crashed
       :service/crash-time ,(current-time)}))
  
  ;; supervisor loop will restart it
  ;; (checks :down status, starts service)
  )
```

**dependency resolution**:
```steel
;; start service only if dependencies are ready
(define (start-service-if-ready service-id)
  (let* ([deps (get-service-dependencies service-id)]
         [all-ready? (every-service-ready? deps)])
    (if all-ready?
        (transact! orchestrator-db
          `({:db/id ,service-id
             :service/status :starting}))
        ;; wait for dependencies
        (log "waiting for dependencies..."))))
```

**supervision loop**:
```steel
;; main supervision loop
(define (supervision-loop orchestrator-db)
  (let loop ()
    ;; 1. find crashed services
    (let ([crashed (q orchestrator-db
                     '[:find ?service
                       :where [?service :service/status :crashed]])])
      ;; 2. restart them
      (for-each restart-service crashed))
    
    ;; 3. find services waiting for dependencies
    (let ([waiting (q orchestrator-db
                     '[:find ?service
                       :where [?service :service/status :waiting]])])
      ;; 4. start if ready
      (for-each start-service-if-ready waiting))
    
    ;; 5. sleep and repeat
    (sleep 5)
    (loop)))
```

**question**: does this feel like supervision? crash-only, auto-restart, dependency-aware, but scaled to clusters! ⚒️

### scheduling (workload placement)

**scheduler selects node for service**:
```steel
;; find best node for service
(define (schedule-service service-id service-spec)
  (let* ([required-resources (service-spec-resources service-spec)]
         [affinity-rules (service-spec-affinity service-spec)]
         [available-nodes (find-available-nodes orchestrator-db
                                                required-resources
                                                affinity-rules)]
         [selected-node (score-nodes available-nodes service-spec)])
    
    ;; assign service to node
    (transact! orchestrator-db
      `({:db/id ,service-id
         :service/node ,selected-node
         :service/status :scheduled}))))
```

**resource tracking**:
```steel
;; track node resources
(eavt 'node-1 :node/cpu-allocated 50 1000)
(eavt 'node-1 :node/memory-allocated 1024 1001)
(eavt 'service-xbdghj :service/cpu-request 2 1002)
(eavt 'service-xbdghj :service/memory-request 512 1002)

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

**question**: can you see how fact queries make scheduling natural? just query for available nodes! 🌾

### distribution (event log sync)

**event log for state sync**:
```steel
;; when orchestrator state changes, publish event
(define (publish-orchestrator-event event)
  (let ([event-bytes (serialize-event event)])
    ;; publish to event log
    (event-log-produce "grainorchestrator-events" event-bytes)))

;; each node subscribes and replays events
(define (subscribe-and-replay orchestrator-db event-log)
  (event-log-consume event-log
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

**question**: does this feel like event sourcing? events determine state, nodes replay to sync! 🕰️

---

## part 6: comparison table

| feature | event-sourced state | immutable facts | process supervision | grainorchestrator |
|---------|---------------------|-----------------|---------------------|-------------------|
| **state model** | computed from events | eavt facts | service states | graindb (eavt facts) |
| **event sourcing** | ✅ yes | ✅ yes | ❌ no | ✅ yes |
| **time-travel** | ✅ replay events | ✅ query any tx | ❌ no | ✅ query any tx |
| **determinism** | ✅ same events → same state | ✅ same facts → same query | ✅ simple state machine | ✅ same events → same state |
| **language** | any functional | steel | c/rust | steel |
| **distribution** | single node | multi-node (cluster) | single machine | multi-node (cluster) |
| **supervision** | agent lifecycle | n/a | ✅ process supervision | ✅ service supervision |
| **scheduling** | n/a | n/a | n/a | ✅ node selection |
| **crash-only** | agent restarts | n/a | ✅ service restarts | ✅ service restarts |
| **dependencies** | agent subscriptions | n/a | ✅ service deps | ✅ service deps |
| **query model** | direct state access | pattern matching queries | n/a | pattern matching queries |

---

## conclusion: synthesis of three patterns

**grainorchestrator.Steel** combines:

1. **event-sourced state's determinism**: state computed from events, perfect reproducibility
2. **immutable facts' queryability**: fine-grained facts, time-travel queries
3. **process supervision's resilience**: crash-only, auto-restart, dependency-aware
4. **steel's simplicity**: unified language, rust performance

**the result**: a cluster orchestration system that's:
- simpler (supervision semantics, not complex apis)
- more reliable (crash-only, deterministic state)
- more debuggable (time-travel queries, event replay)
- unified (all steel, no yaml/json config hell)

**question**: does this vision make sense? combine the best of event sourcing, immutable facts, and supervision into a modern orchestration system! 🌾⚒️🕰️

---

**copyright © 3x39**  
**authors**: kae3g (kj3x39, @risc.love)  
**status**: design specification - ready for implementation  
**now == next + 1 🌾⚒️🕰️**
