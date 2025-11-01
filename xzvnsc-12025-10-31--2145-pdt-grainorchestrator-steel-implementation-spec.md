# grainorchestrator: steel implementation specification

**grainorder**: xzvnsc  
**graintime**: 12025-10-31--2145-pdt--moon-dhanistha--asc-canc17--sun-06h--teamtransform08  
**author**: kae3g (kj3x39, @risc.love)  
**team**: teamtransform08 (scorpio ♏ / VIII. strength)  
**type**: implementation specification / steel code design  
**status**: ready for implementation

---

## abstract

this document specifies the steel implementation of **grainorchestrator**, a kubernetes replacement inspired by s6 supervision semantics, arvo event sourcing, and graindb queryability.

**key questions**: how do we structure the steel code? what are the core modules? how do we integrate with graindb? does this make sense? 🌾⚒️

---

## architecture overview

```
grainorchestrator/
├── daemon/
│   └── grainorchestrator-daemon.scm    ; main daemon entry point
├── core/
│   ├── state.scm                        ; orchestrator state (graindb integration)
│   ├── supervision.scm                  ; s6-style supervision
│   ├── scheduler.scm                    ; pod scheduling logic
│   └── events.scm                       ; event sourcing
├── api/
│   ├── pods.scm                         ; pod management api
│   ├── nodes.scm                        ; node management api
│   └── services.scm                    ; service discovery api
└── utils/
    ├── resources.scm                     ; resource tracking
    └── health.scm                       ; health checks
```

---

## module 1: state.scm (graindb integration)

### purpose

manages orchestrator state using graindb. all state changes are facts. queries use datalog.

### core data structures

```steel
;; orchestrator state schema
(define orchestrator-schema
  '{:pod/id {:db/valueType :db.type/string
             :db/cardinality :db.cardinality/one
             :db/unique :db.unique/identity}
    :pod/node {:db/valueType :db.type/string
               :db/cardinality :db.cardinality/one}
    :pod/status {:db/valueType :db.type/keyword
                 :db/cardinality :db.cardinality/one}
    :pod/spec {:db/valueType :db.type/string  ; json pod spec
               :db/cardinality :db.cardinality/one}
    :pod/cpu-request {:db/valueType :db.type/number
                       :db/cardinality :db.cardinality/one}
    :pod/memory-request {:db/valueType :db.type/number
                          :db/cardinality :db.cardinality/one}
    :node/id {:db/valueType :db.type/string
              :db/cardinality :db.cardinality/one
              :db/unique :db.unique/identity}
    :node/status {:db/valueType :db.type/keyword
                  :db/cardinality :db.cardinality/one}
    :node/cpu-total {:db/valueType :db.type/number
                     :db/cardinality :db.cardinality/one}
    :node/memory-total {:db/valueType :db.type/number
                        :db/cardinality :db.cardinality/one}
    :node/cpu-allocated {:db/valueType :db.type/number
                          :db/cardinality :db.cardinality/one}
    :node/memory-allocated {:db/valueType :db.type/number
                             :db/cardinality :db.cardinality/one}})

;; create orchestrator database
(define (make-orchestrator-db)
  (let ([db (make-graindb)])
    (install-schema db orchestrator-schema)))
```

### state queries

```steel
;; query: find all running pods
(define (get-running-pods db)
  (q db
    '[:find ?pod ?node
      :where [?pod :pod/status :running ?tx]
             [(max-tx ?pod :pod/status) ?max-tx]
             [(= ?tx ?max-tx)]
             [?pod :pod/node ?node ?tx2]
             [(max-tx ?pod :pod/node) ?max-tx2]
             [(= ?tx2 ?max-tx2)]]))

;; query: find crashed pods
(define (get-crashed-pods db)
  (q db
    '[:find ?pod ?node
      :where [?pod :pod/status :crashed ?tx]
             [(max-tx ?pod :pod/status) ?max-tx]
             [(= ?tx ?max-tx)]
             [?pod :pod/node ?node ?tx2]
             [(max-tx ?pod :pod/node) ?max-tx2]
             [(= ?tx2 ?max-tx2)]]))

;; query: find nodes with available resources
(define (get-available-nodes db required-cpu required-memory)
  (q db
    `[:find ?node ?available-cpu ?available-memory
      :where [?node :node/status :up ?tx1]
             [(max-tx ?node :node/status) ?max-tx1]
             [(= ?tx1 ?max-tx1)]
             [?node :node/cpu-total ?total-cpu ?tx2]
             [(max-tx ?node :node/cpu-total) ?max-tx2]
             [(= ?tx2 ?max-tx2)]
             [?node :node/cpu-allocated ?allocated-cpu ?tx3]
             [(max-tx ?node :node/cpu-allocated) ?max-tx3]
             [(= ?tx3 ?max-tx3)]
             [(- ?total-cpu ?allocated-cpu) ?available-cpu]
             [(>= ?available-cpu ,required-cpu)]
             [?node :node/memory-total ?total-mem ?tx4]
             [(max-tx ?node :node/memory-total) ?max-tx4]
             [(= ?tx4 ?max-tx4)]
             [?node :node/memory-allocated ?allocated-mem ?tx5]
             [(max-tx ?node :node/memory-allocated) ?max-tx5]
             [(= ?tx5 ?max-tx5)]
             [(- ?total-mem ?allocated-mem) ?available-memory]
             [(>= ?available-memory ,required-memory)]]))

;; query: get pod dependencies
(define (get-pod-dependencies db pod-id)
  (q db
    `[:find ?dep
      :where [,pod-id :pod/depends-on ?dep]]))
```

### state mutations

```steel
;; create pod
(define (create-pod db pod-id pod-spec)
  (transact! db
    `({:db/id ,pod-id
       :pod/status :pending
       :pod/spec ,(json-stringify pod-spec)
       :pod/cpu-request ,(pod-spec-cpu pod-spec)
       :pod/memory-request ,(pod-spec-memory pod-spec)})))

;; update pod status
(define (update-pod-status db pod-id new-status)
  (transact! db
    `({:db/id ,pod-id
       :pod/status ,new-status})))

;; assign pod to node
(define (assign-pod-to-node db pod-id node-id)
  (let* ([pod-spec (get-pod-spec db pod-id)]
         [cpu-request (pod-spec-cpu pod-spec)]
         [memory-request (pod-spec-memory pod-spec)])
    (transact! db
      `({:db/id ,pod-id
         :pod/node ,node-id
         :pod/status :scheduled}
        {:db/id ,node-id
         :node/cpu-allocated ,(+ (get-node-cpu-allocated db node-id) cpu-request)}
        {:db/id ,node-id
         :node/memory-allocated ,(+ (get-node-memory-allocated db node-id) memory-request)}))))

;; register node
(define (register-node db node-id node-spec)
  (transact! db
    `({:db/id ,node-id
       :node/status :up
       :node/cpu-total ,(node-spec-cpu node-spec)
       :node/memory-total ,(node-spec-memory node-spec)
       :node/cpu-allocated 0
       :node/memory-allocated 0})))
```

**question**: see how graindb makes state management natural? queries find data, transactions add facts! 🌾

---

## module 2: supervision.scm (s6-style supervision)

### purpose

implements s6-style process supervision: crash-only design, auto-restart, dependency resolution.

### supervision semantics

```steel
;; pod states (like s6 service states)
(define pod-states
  '(:pending    ; waiting to be scheduled
    :scheduled  ; assigned to node, waiting to start
    :starting   ; pod is starting
    :running    ; pod is running
    :crashed    ; pod crashed (will be restarted)
    :finishing  ; pod is stopping (graceful shutdown)
    :stopped))  ; pod is stopped (won't restart)

;; supervision tick (like s6-svscan)
(define (supervision-tick db)
  ;; 1. restart crashed pods
  (let ([crashed (get-crashed-pods db)])
    (for-each (lambda (pod-node)
                (let ([pod-id (car pod-node)])
                  (restart-pod db pod-id)))
              crashed))
  
  ;; 2. start scheduled pods (if dependencies ready)
  (let ([scheduled (get-scheduled-pods db)])
    (for-each (lambda (pod-id)
                (if (pod-dependencies-ready? db pod-id)
                    (start-pod db pod-id)
                    (log (string-append "pod " pod-id " waiting for dependencies"))))
              scheduled))
  
  ;; 3. check running pods (health checks)
  (let ([running (get-running-pods db)])
    (for-each (lambda (pod-node)
                (let ([pod-id (car pod-node)])
                  (check-pod-health db pod-id)))
              running)))

;; restart crashed pod
(define (restart-pod db pod-id)
  ;; check restart policy
  (let ([restart-policy (get-pod-restart-policy db pod-id)])
    (if (or (equal? restart-policy :always)
            (equal? restart-policy :on-failure))
        (begin
          ;; mark as restarting
          (update-pod-status db pod-id :starting)
          ;; actually start the pod (calls node api)
          (start-pod-on-node db pod-id (get-pod-node db pod-id)))
        ;; restart-policy :never, don't restart
        (update-pod-status db pod-id :stopped))))

;; start pod (if dependencies ready)
(define (start-pod db pod-id)
  (let ([node-id (get-pod-node db pod-id)])
    (if (pod-dependencies-ready? db pod-id)
        (begin
          (update-pod-status db pod-id :starting)
          (start-pod-on-node db pod-id node-id))
        (log (string-append "pod " pod-id " dependencies not ready")))))

;; check if pod dependencies are ready
(define (pod-dependencies-ready? db pod-id)
  (let ([deps (get-pod-dependencies db pod-id)])
    (every? (lambda (dep-id)
              (let ([dep-status (get-pod-status db dep-id)])
                (equal? dep-status :running)))
            deps)))

;; health check (simplified)
(define (check-pod-health db pod-id)
  ;; ping pod health endpoint
  ;; if unhealthy, mark as crashed (supervision will restart)
  (let ([healthy? (ping-pod-health pod-id)])
    (if (not healthy?)
        (update-pod-status db pod-id :crashed)
        #t)))
```

### supervision loop

```steel
;; main supervision loop (like s6-svscan)
(define (supervision-loop db)
  (let loop ()
    ;; run supervision tick
    (supervision-tick db)
    
    ;; sleep 5 seconds (like s6)
    (sleep 5)
    
    ;; repeat forever
    (loop)))
```

**question**: does this feel like s6? crash-only, auto-restart, dependency-aware, but for pods instead of processes! ⚒️

---

## module 3: scheduler.scm (pod scheduling)

### purpose

implements kubernetes-style pod scheduling: node selection, resource tracking, affinity rules.

### scheduling logic

```steel
;; schedule pod to best node
(define (schedule-pod db pod-id pod-spec)
  ;; 1. find available nodes
  (let* ([required-cpu (pod-spec-cpu pod-spec)]
         [required-memory (pod-spec-memory pod-spec)]
         [available-nodes (get-available-nodes db required-cpu required-memory)])
    
    (if (null? available-nodes)
        ;; no nodes available, keep pending
        (log (string-append "pod " pod-id " cannot be scheduled: no available nodes"))
        ;; 2. score nodes
        (let* ([scored-nodes (score-nodes available-nodes pod-spec)]
               [best-node (car (sort scored-nodes > score))])
          ;; 3. assign pod to best node
          (assign-pod-to-node db pod-id (car best-node))))))

;; score nodes (simple: prefer nodes with more resources)
(define (score-nodes nodes pod-spec)
  (map (lambda (node)
         (let ([node-id (car node)]
               [available-cpu (cadr node)]
               [available-memory (caddr node)])
           ;; score = available resources
           (list node-id (+ available-cpu (* available-memory 0.001)))))
       nodes))

;; scheduler loop
(define (scheduler-loop db)
  (let loop ()
    ;; find pending pods
    (let ([pending (get-pending-pods db)])
      ;; schedule each one
      (for-each (lambda (pod-id)
                  (let ([pod-spec (get-pod-spec db pod-id)])
                    (schedule-pod db pod-id pod-spec)))
                pending))
    
    ;; sleep 10 seconds
    (sleep 10)
    
    ;; repeat
    (loop)))
```

**question**: see how graindb queries make scheduling natural? just query for available nodes! 🌾

---

## module 4: events.scm (event sourcing)

### purpose

manages event log for distributed state sync (like arvo event replay).

### event types

```steel
;; orchestrator event types
(define event-types
  '(:pod-created
    :pod-scheduled
    :pod-started
    :pod-crashed
    :pod-stopped
    :node-registered
    :node-unregistered
    :node-updated))

;; event structure
(struct orchestrator-event
  (type      ; event type
   pod-id    ; pod/node id (or #f)
   data      ; event data (map)
   timestamp ; wall-clock time
   tx-id)    ; transaction id (from graindb)
  #:transparent)

;; publish event to event log
(define (publish-event event-log event)
  (let ([event-bytes (serialize-event event)])
    ;; publish to kafka/icp
    (kafka-produce event-log
                   "grainorchestrator-events"
                   event-bytes)))

;; subscribe and replay events
(define (subscribe-and-replay db event-log)
  (kafka-consume event-log
                 "grainorchestrator-events"
                 (lambda (event-bytes)
                   (let ([event (deserialize-event event-bytes)])
                     ;; apply event to local db
                     (apply-event db event)))))

;; apply event to database
(define (apply-event db event)
  (match (orchestrator-event-type event)
    [':pod-created
     (create-pod db
                (orchestrator-event-pod-id event)
                (orchestrator-event-data event))]
    [':pod-scheduled
     (assign-pod-to-node db
                         (orchestrator-event-pod-id event)
                         (hash-ref (orchestrator-event-data event) 'node-id))]
    [':pod-started
     (update-pod-status db
                       (orchestrator-event-pod-id event)
                       :running)]
    [':pod-crashed
     (update-pod-status db
                       (orchestrator-event-pod-id event)
                       :crashed)]
    ;; ... other event types
    ))
```

**question**: does this feel like arvo? events determine state, nodes replay to sync! 🕰️

---

## module 5: daemon entry point

### main daemon script

```steel
#!/usr/bin/env steel
;; grainorchestrator-daemon.scm
;; system graindaemon for cluster orchestration

(require "core/state.scm")
(require "core/supervision.scm")
(require "core/scheduler.scm")
(require "core/events.scm")

;; initialize orchestrator database
(define orchestrator-db (make-orchestrator-db))

;; connect to event log
(define event-log (connect-event-log "grainorchestrator-events"))

;; signal handling (for graceful shutdown)
(define (setup-signal-handlers)
  (signal-handler SIGTERM
                  (lambda (sig)
                    (displayln "🌾 [grainorchestrator] received sigterm, shutting down...")
                    (exit 0)))
  (signal-handler SIGINT
                  (lambda (sig)
                    (displayln "🌾 [grainorchestrator] received sigint, shutting down...")
                    (exit 1))))

;; main entry point
(define (main)
  ;; set up signal handlers
  (setup-signal-handlers)
  
  ;; initialize database from event log (if replaying)
  (if (getenv "GRAINORCHESTRATOR_REPLAY")
      (begin
        (displayln "🌾 [grainorchestrator] replaying events from log...")
        (replay-events orchestrator-db event-log)))
  
  ;; start supervision loop (in background thread)
  (spawn-thread (lambda ()
                  (displayln "🌾 [grainorchestrator] starting supervision loop...")
                  (supervision-loop orchestrator-db)))
  
  ;; start scheduler loop (in background thread)
  (spawn-thread (lambda ()
                  (displayln "🌾 [grainorchestrator] starting scheduler loop...")
                  (scheduler-loop orchestrator-db)))
  
  ;; start event sync loop (in background thread)
  (spawn-thread (lambda ()
                  (displayln "🌾 [grainorchestrator] starting event sync loop...")
                  (subscribe-and-replay orchestrator-db event-log)))
  
  ;; wait forever (or until signal)
  (displayln "🌾 [grainorchestrator] daemon running...")
  (sleep-forever))

;; run main
(main)
```

**question**: see how this combines everything? supervision + scheduling + event sync, all in steel! ⚒️🌾

---

## s6 service directory structure

to run grainorchestrator as an s6 service:

```
/etc/s6/sv/grainorchestrator/
├── run           ; start script
├── finish        ; cleanup script (optional)
└── notification-fd ; readiness signal (optional)
```

**run script**:
```bash
#!/bin/sh
exec steel /usr/local/bin/grainorchestrator-daemon.scm
```

**finish script** (optional):
```bash
#!/bin/sh
# cleanup on shutdown
rm -f /var/run/grainorchestrator.pid
```

---

## integration with graindb

grainorchestrator uses graindb as its state store. this means:

1. **all state is facts**: pods, nodes, status changes are all eavt tuples
2. **queries are datalog**: find pods, nodes, resources using datalog queries
3. **time-travel debugging**: query historical state to debug issues
4. **event sourcing**: state changes produce events, events sync across nodes

**benefits**:
- simple state management (just add facts)
- powerful queries (datalog is expressive)
- built-in audit trail (all changes preserved)
- distributed sync (event log replay)

---

## testing strategy

### unit tests

test each module independently:

```steel
;; test supervision logic
(define (test-supervision)
  (let ([db (make-orchestrator-db)])
    ;; create crashed pod
    (create-pod db "pod-1" pod-spec)
    (update-pod-status db "pod-1" :crashed)
    
    ;; run supervision tick
    (supervision-tick db)
    
    ;; check pod was restarted
    (assert (equal? (get-pod-status db "pod-1") :starting))))

;; test scheduler
(define (test-scheduler)
  (let ([db (make-orchestrator-db)])
    ;; register node
    (register-node db "node-1" node-spec)
    
    ;; create pending pod
    (create-pod db "pod-1" pod-spec)
    
    ;; schedule pod
    (schedule-pod db "pod-1" pod-spec)
    
    ;; check pod assigned to node
    (assert (equal? (get-pod-node db "pod-1") "node-1"))))
```

### integration tests

test full daemon with mock event log:

```steel
;; test event sync
(define (test-event-sync)
  (let* ([db1 (make-orchestrator-db)]
         [db2 (make-orchestrator-db)]
         [event-log (make-mock-event-log)])
    
    ;; create pod on db1
    (create-pod db1 "pod-1" pod-spec)
    (publish-event event-log (make-event :pod-created "pod-1" pod-spec))
    
    ;; sync to db2
    (subscribe-and-replay db2 event-log)
    
    ;; check db2 has pod
    (assert (pod-exists? db2 "pod-1"))))
```

---

## deployment

### as s6 service

install grainorchestrator as an s6 service:

```bash
# create service directory
mkdir -p /etc/s6/sv/grainorchestrator

# create run script
cat > /etc/s6/sv/grainorchestrator/run << 'EOF'
#!/bin/sh
exec steel /usr/local/bin/grainorchestrator-daemon.scm
EOF

chmod +x /etc/s6/sv/grainorchestrator/run

# create symlink to enable service
ln -s /etc/s6/sv/grainorchestrator /service/grainorchestrator
```

### as systemd service (alternative)

```ini
[Unit]
Description=Grain Orchestrator Daemon
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/steel /usr/local/bin/grainorchestrator-daemon.scm
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

---

## next steps

1. **implement core modules**: state.scm, supervision.scm, scheduler.scm, events.scm
2. **integrate with graindb**: use graindb as state store
3. **add event log**: kafka/icp integration for distributed sync
4. **test supervision**: verify crash-only semantics
5. **test scheduling**: verify pod placement
6. **production features**: health checks, rolling updates, service discovery

---

**copyright © 3x39**  
**authors**: kae3g (kj3x39, @risc.love)  
**status**: implementation specification - ready for coding  
**now == next + 1 🌾⚒️**

