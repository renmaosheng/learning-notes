https://github.com/agent-substrate/substrate 

Agent Substrate is a micro-scheduler above Kubernetes. Old OS term: cooperative multitasking for stateful sandboxes.

Kubernetes schedules persistent worker Pods. Substrate schedules logical actors into them.

Idle actor: checkpoint the gVisor sandbox, free the worker, later restore the actor into any available worker when traffic arrives.

## Key detail: Actors are not K8s objects.

`WorkerPool` and `ActorTemplate` are CRDs in `api/v1alpha1`. Actors live in Substrate's control-plane state: Valkey/Redis.

Keys: `actor:<id>`, `worker:<namespace>:<pool>:<pod>`, `lock:actor:<id>`.

Actor record: status, active worker Pod namespace/name/IP, `last_snapshot`, `in_progress_snapshot`, version. Workers mirror Pods labeled `ate.dev/worker-pool`.

Mental model:

K8s: capacity/templates.
Valkey: actor/worker truth.
Object storage: frozen memory/filesystem.
Envoy: wake-on-request.
`atelet`/`ateom`: `runsc`.

Request path: `<actor-id>.actors.resources.substrate.ate.dev`.

Envoy's `ext_proc` parses `Host` / `:authority`, calls `ResumeActor` through `ateapi`, then rewrites target to the assigned worker Pod IP.

Resume is custom scheduling: load Actor from Valkey and ActorTemplate from Kubernetes, pick a free worker, mark worker busy, mark actor `RESUMING`, call `atelet`, mark `RUNNING`.

If `last_snapshot` exists, `atelet` restores it. Else use the template `goldenSnapshot`. Else cold boot from the template spec.

Suspend is explicit. Not magic idle detection in the router.

`kubectl-ate` can call `SuspendActor(actorID)`. The ActorTemplate controller uses it for golden snapshots. An agent can call it itself.

The `agent-secret` demo answers the HTTP request, then dials `api.ate-system.svc.cluster.local:443` and calls `SuspendActor(actorID)`.

That is the cooperative multitasking bit. In a real stack, this likely belongs in the agent runtime / SDK: "I am idle now; checkpoint me."

Runtime path: `atelet` fetches `runsc` and assembles OCI bundles. `ateom` runs inside the worker Pod, moves `eth0` into an interior netns, and runs `runsc create/start/checkpoint/restore`.

This is not "a Pod per agent". It is warm worker Pods reused as physical execution slots for many more logical actors over time.

## what problem it solves? 
Agent Substrate is a micro-scheduler above Kubernetes. Persistent warm worker Pods are execution slots for many more logical actors. It provides a framework to spawn hundreds of thousands of agents. 
