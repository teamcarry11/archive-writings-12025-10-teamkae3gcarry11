# event-sourced state, immutable facts, and process supervision: design comparison for grainorchestrator

**grainorder**: xzvnsc  
**graintime**: 12025-10-31--2130-pdt--moon-dhanistha--asc-canc17--sun-06h--teamtransform08  
**author**: kae3g (kj3x39, @risc.love)  
**team**: teamtransform08 (scorpio ♏ / VIII. strength)  
**type**: architectural study / state model comparison / system design  
**status**: comprehensive analysis and design specification

---

## abstract

this document explores three powerful patterns for managing system state: event-sourced state computation, immutable fact databases, and process supervision. we'll see how each pattern solves different problems, then propose **grainorchestrator**—a distributed orchestration system that combines all three, written entirely in steel.

event-sourced state computes current state as a pure function of event history. immutable fact databases store every change as a new fact, enabling time-travel queries. process supervision manages service lifecycles with crash-only semantics. grainorchestrator brings these together for cluster orchestration.

**key questions**: how do these patterns complement each other? what can we learn from each approach? can we build something simpler and more reliable by combining them? does this make sense? 🌾⚒️

---

## part 1: event-sourced state computation

### what is event sourcing?

event sourcing is a pattern where current state is computed from an event log, rather than stored directly. think of it like git: you don't store every commit's full file tree. you store commits (events), and compute the current state by replaying them.

**the core idea**:
```
current state = fold(event-history, initial-state)
```

every operation produces an event. the event log is append-only. the current state is computed by folding events over an initial state.

### core principles

**1. determinism**
```
same event sequence → same state (always!)
```

given the same event log, the system always produces the same state. this enables:
- perfect reproducibility
- debugging by replay
- state sync across nodes
- formal verification

**question**: can you see why determinism matters? if we can replay events and get the same result, we can debug production issues by replaying the exact sequence of events! 🕰️

**2. immutability**
```
old events never change
old states can be recomputed
```

events are immutable. states are computed values, not stored data. you can recompute any historical state by replaying events up to that point.

**3. functional core**
```
state = f(event-log)
```

the state computation is a pure function. no side effects, no randomness, no external state. this makes it:
- testable (same input = same output)
- cacheable (memoize state computation)
- parallelizable (replay events in parallel)

**question**: why does functional core matter? if state computation has no side effects, we can test it with pure inputs, cache results, and replay events safely. does this make sense?

### architecture layers

```
┌─────────────────────────────────────────┐
│  applications (service logic)           │
├─────────────────────────────────────────┤
│  kernel (state computation)             │
│    • event processing                   │
│    • state transitions                  │
│    • functional core                   │
├─────────────────────────────────────────┤
│  runtime (event persistence)            │
│    • event log storage                  │
│    • state computation engine          │
│    • host os interface                  │
└─────────────────────────────────────────┘
```

**the state lives in the kernel layer** (computation). the runtime handles persistence and i/o.

### state structure

the computed state contains:
- **service state**: all running services and their configurations
- **resource state**: cpu, memory, network allocations
- **system state**: network topology, node health
- **event queue**: pending events waiting to be processed

**key insight**: all of this is computed from events. there's no separate "database" storing state—the state IS the computation.

### event types

events include:
- **service-created**: new service registered
- **service-started**: service began running
- **service-stopped**: service exited
- **service-crashed**: service failed unexpectedly
- **resource-allocated**: resources assigned to service
- **node-joined**: new node joined cluster
- **node-left**: node disconnected

**each event transforms the state**:
```
state-after = apply-event(state-before, event)
```

the `apply-event` function is pure—same state + same event = same result.

### example: service state transition

```steel
;; before event
(define state-before
  '{:services ['service-1 'service-2]
    :resources {:cpu-allocated 50}})

;; event: service-1 started
(define event
  '{:type :service-started
    :service-id 'service-1
    :timestamp 1000})

;; after event
(define state-after
  '{:services ['service-1-running 'service-2]
    :resources {:cpu-allocated 55}})

;; apply-event is pure!
;; (equal? state-after (apply-event state-before event))
```

**question**: can you see how this enables perfect reproducibility? replay the same events, get the same state! 🕰️

---

## part 2: immutable fact databases

### what is an immutable fact database?

an immutable fact database stores every change as a new fact, rather than updating existing records. the current state is computed by selecting the newest fact for each entity-attribute pair.

**think of it like event sourcing**: the database doesn't "update" records. it adds new facts. the current state is computed by filtering facts.

### core principles

**1. immutable facts**
```
every change = new fact
old facts never deleted
```

"updates" in an immutable database are actually new facts with higher transaction ids. the old fact remains, enabling time-travel queries.

**question**: why keep old facts? if we can query any point in time, we can debug issues by seeing exactly what the state was when something happened. does this make sense?

**2. four indexes**

to make queries fast, we need multiple sorted indexes:

```
eavt: entity → attribute → value → time
aevt: attribute → entity → value → time
avet: attribute → value → entity → time
vaet: value → attribute → entity → time
```

four sorted indexes make different query patterns fast. each index is a btree sorted by the tuple components.

**question**: why four indexes? different queries need different access patterns. finding all attributes of an entity needs eavt. finding all entities with a certain attribute value needs avet. does this make sense?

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

in a distributed system, each node has a local database. writes go to an event log. nodes replay events to stay in sync.

### database state structure

the database contains:
- **four indexes**: eavt, aevt, avet, vaet (btrees)
- **max-tx**: current transaction id
- **schema**: attribute definitions

**key insight**: like event sourcing, the database state is computed. the "database" is just a collection of indexes over immutable facts. you can recompute any historical state by filtering facts.

### transaction model

```steel
;; transaction adds new facts
(define-values (db-new tx-report)
  (transact! db-old
    '({:db/id xbdghj
       :service/name "web-server"
       :service/status :running})))

;; db-old unchanged!
;; db-new is new value with additional facts
```

transactions are pure functions:
```
db-new = transact(db-old, tx-data)
```

same db-old + same tx-data = same db-new.

**question**: see how transactions are pure? same input always produces same output. this makes testing easy—we can test transactions with known inputs and verify outputs. does this make sense?

### query model

```steel
;; query current state (newest facts)
(q db
  '[:find ?status
    :where [?e :service/name "web-server"]
           [?e :service/status ?status]])

;; query historical state (time-travel!)
(q (as-of db 1000)
  '[:find ?status
    :where [?e :service/name "web-server"]
           [?e :service/status ?status]])
```

queries are also pure functions:
```
results = query(db, query-clauses)
```

same db + same query = same results.

**question**: does this feel similar to event sourcing? both compute state from immutable events/facts! 🌾

---

## part 3: process supervision

### what is process supervision?

process supervision is a pattern for managing service lifecycles: starting services, monitoring them, restarting them when they crash, and handling dependencies between services.

**key principles**:
- **crash-only**: services exit cleanly, supervisor restarts
- **simple state**: down → up → finishing → down
- **dependency-aware**: wait for dependencies before starting
- **minimal**: small codebase, few moving parts

**question**: why crash-only? if crashes are normal, not exceptional, we can design the system to handle them gracefully. services exit, supervisor restarts them. does this make sense?

### supervision state model

**service states**:
```steel
(define service-states
  '(:down      ; not running
    :up        ; running
    :finishing ; stopping (sending sigterm)
    :ready))   ; running and ready (health check passed)
```

**state transitions**:
```
:down → :up         (start)
:up → :finishing    (stop, send sigterm)
:finishing → :down  (process exited)
:down → :up         (auto-restart by supervisor)
```

**question**: see how simple the state machine is? just four states, clear transitions. this makes supervision predictable and debuggable. does this make sense?

### supervision loop

```steel
;; supervision tick
(define (supervision-tick services)
  (map (lambda (service)
         (if (equal? (service-state service) :down)
             (start-service service)  ; auto-restart!
             service))
       services))
```

**key insight**: supervision is crash-only. services are expected to exit. the supervisor restarts them. this makes the system resilient—crashes are normal, not exceptional.

**question**: can you see how crash-only design simplifies things? if services always exit cleanly, we don't need complex state management. supervisor just restarts them. does this make sense?

### supervision tree

```
supervisor (root)
    ├─ supervise → service1
    ├─ supervise → service2
    └─ supervise → logger
```

each supervisor monitors one service. if it crashes, the supervisor restarts it automatically.

**question**: can we scale this to clusters? multiple nodes, service dependencies, health checks, rolling updates? 🌾

---

## part 4: comparison: event sourcing vs immutable facts vs supervision

### similarities (shared philosophy)

**1. immutability**
- **event sourcing**: events never change, states recomputed
- **immutable facts**: facts never change, queries filter by time
- **supervision**: service states transition predictably
- **all**: history preserved, reproducible

**2. determinism**
- **event sourcing**: same events → same state
- **immutable facts**: same facts → same query results
- **supervision**: same inputs → same state transitions
- **all**: reproducible, testable, debuggable

**3. functional core**
- **event sourcing**: state computation is pure function
- **immutable facts**: transactions and queries are pure functions
- **supervision**: state transitions are deterministic
- **all**: no side effects in core logic

**question**: see how all three patterns share these principles? immutability, determinism, functional core. these make systems predictable and debuggable. does this make sense?

### differences (design choices)

**1. state representation**
- **event sourcing**: single computed state (monolithic)
- **immutable facts**: four indexes (structured for queries)
- **supervision**: simple state machine (service states)
- **insight**: event sourcing optimizes for computation, immutable facts optimize for query patterns, supervision optimizes for lifecycle management

**2. event granularity**
- **event sourcing**: coarse-grained (service messages, system events)
- **immutable facts**: fine-grained (individual attribute changes)
- **supervision**: medium-grained (service lifecycle events)
- **insight**: different granularities suit different use cases

**3. query model**
- **event sourcing**: no queries (read computed state directly)
- **immutable facts**: datalog queries (pattern matching)
- **supervision**: no queries (check service state directly)
- **insight**: immutable facts excel at complex queries, event sourcing and supervision are simpler

**4. distribution model**
- **event sourcing**: single node (one state per node)
- **immutable facts**: multi-node (each node has local db, sync via events)
- **supervision**: single node (one supervisor per node)
- **insight**: immutable facts are designed for distribution, event sourcing and supervision can be distributed with event logs

**question**: can you see how these patterns complement each other? event sourcing provides determinism, immutable facts provide queryability, supervision provides lifecycle management. what if we combined them? 🌾

---

## part 5: grainorchestrator design (synthesis)

### vision: combining all three patterns

**grainorchestrator** is a distributed orchestration system written entirely in steel. it combines:
- **event sourcing**: deterministic state from event log
- **immutable facts**: fine-grained facts, time-travel queries
- **process supervision**: crash-only, auto-restart, dependency-aware

**think of it as**: supervision scaled to clusters, with event sourcing's determinism and immutable facts' queryability, all in steel.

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
│                    │  (kafka/icp)  │                   │
│                    └────────────────┘                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**each node runs a graindaemon** (steel script) that:
- supervises services (like supervision)
- schedules pods (like distributed scheduling)
- routes traffic (like service discovery)
- syncs state via event log (like event sourcing)

**question**: see how this combines everything? supervision for lifecycle, event sourcing for determinism, immutable facts for queries. does this make sense?

### state model: event-sourced immutable facts

**the orchestrator state is an immutable fact database**:

```steel
;; orchestrator state as facts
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

**question**: see how this combines event sourcing with immutable facts? every operation is a fact, state is computed! 🌾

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

### scheduling (distributed placement)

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

**question**: can you see how immutable facts make scheduling natural? just query for available nodes! 🌾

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

**question**: does this feel like event sourcing? events determine state, nodes replay to sync! 🕰️

---

## part 6: synthesis: what can we learn?

**from event sourcing**:
- deterministic state reconstruction enables perfect debugging
- event sourcing simplifies state management
- functional core makes testing easy
- time-travel is powerful for debugging

**from immutable facts**:
- fine-grained facts enable precise queries
- four indexes optimize different access patterns
- time-travel queries are built-in, not just replay
- distributed via event log (cluster-friendly)

**from supervision**:
- crash-only design makes systems resilient
- simple state machines are predictable
- dependency resolution prevents cascading failures
- auto-restart handles failures gracefully

**combined insight**: we can build a system that:
- uses event sourcing like deterministic state (replay events)
- stores fine-grained facts like immutable databases (precise queries)
- supervises services like process supervision (crash-only, auto-restart)
- runs in steel (unified language)
- orchestrates distributed services (cluster management)

**question**: does this synthesis make sense? combine event sourcing's determinism with immutable facts' queryability and supervision's lifecycle management, all in steel! ⚒️

---

## part 7: implementation roadmap

### phase 1: core immutable fact database integration

**goal**: use graindb as orchestrator state store

```steel
;; orchestrator state schema
(define orchestrator-schema
  '{:service/id {:db/valueType :db.type/string
                 :db/cardinality :db.cardinality/one
                 :db/unique :db.unique/identity}
    :service/node {:db/valueType :db.type/string
                   :db/cardinality :db.cardinality/one}
    :service/status {:db/valueType :db.type/keyword
                     :db/cardinality :db.cardinality/one}
    :service/spec {:db/valueType :db.type/string  ; json
                   :db/cardinality :db.cardinality/one}
    :node/id {:db/valueType :db.type/string
              :db/cardinality :db.cardinality/one
              :db/unique :db.unique/identity}
    :node/status {:db/valueType :db.type/keyword
                  :db/cardinality :db.cardinality/one}})
```

**deliverable**: orchestrator state stored in graindb

### phase 2: supervision loop

**goal**: implement crash-only supervision

```steel
;; supervision semantics
(define (supervision-tick orchestrator-db)
  ;; find crashed services
  ;; restart them
  ;; check dependencies
  ;; start ready services
  )
```

**deliverable**: crash-only service supervision

### phase 3: scheduler

**goal**: implement distributed scheduling

```steel
;; scheduler selects nodes for services
(define (schedule-service service-id service-spec orchestrator-db)
  ;; find available nodes
  ;; score nodes
  ;; assign service to best node
  )
```

**deliverable**: service scheduling with resource tracking

### phase 4: event log sync

**goal**: distributed state via event log

```steel
;; publish orchestrator events
(define (publish-event event event-log)
  ;; serialize event
  ;; publish to kafka/icp
  )

;; subscribe and replay
(define (subscribe-and-replay orchestrator-db event-log)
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
- security policies

**deliverable**: complete distributed orchestration system

---

## conclusion: synthesis of three patterns

**grainorchestrator** combines:

1. **event sourcing's determinism**: state computed from events, perfect reproducibility
2. **immutable facts' queryability**: fine-grained facts, time-travel queries
3. **supervision's lifecycle management**: crash-only, auto-restart, dependency-aware
4. **steel's simplicity**: unified language, rust performance

**the result**: a distributed orchestration system that's:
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

