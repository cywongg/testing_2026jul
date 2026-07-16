# Infrastructure, Kubernetes & CI/CD

*Cubist JD: "configuration and change management," "production deployment." You do this daily — articulate it.*

## Core concepts
- K8s objects: Pod, Deployment, StatefulSet, Service, ConfigMap/Secret, Ingress
- Scheduling & resources: requests vs limits, OOMKill, CPU throttling, node affinity
- Probes: liveness vs readiness vs startup — and what each *actually* triggers
- Rollouts: rolling update, blue-green, canary; rollback mechanics
- Debug loop: `kubectl describe/logs/events/exec`, CrashLoopBackOff causes
- CI/CD: pipeline stages, artifact versioning, environment promotion, trunk-based vs gitflow
- Config management: Ansible/Puppet (you have both) — declarative desired state, idempotency
- Change management in trading: release windows, approvals, rollback plans, why Friday deploys are banned near expiry dates
- Service discovery (Consul), message brokers (RabbitMQ: acks, DLQs, durable queues), S3 as blob storage

## Interview questions
1. Liveness vs readiness probe — what breaks if you confuse them? (restart storms vs traffic to dead pods)
2. Pod is CrashLoopBackOff. Full diagnosis path.
3. Your app has invisible latency spikes in K8s but not on bare metal. Ideas? (CPU limits throttling, noisy neighbors)
4. Design a deploy pipeline for a trading service that can't have downtime during market hours.
5. RabbitMQ consumer dies mid-message — what happens? (ack semantics, redelivery, poison messages → DLQ)
6. How do you manage config across dev/UAT/prod without drift?
7. What makes a deployment safe to roll back? (schema changes! backwards compatibility)

## Your work-experience examples
- **K8s prod support for quant research workloads:** name real incident types you handled.
- **Flask automation across JIRA/Jenkins/change-management, 60% faster cycles:** the "development of better processes and tools" bullet in the JD — this is your proof. What was manual before? What did you automate? What approvals remained human and why?
- **Ansible/Puppet:** config drift prevention; one example of a config change gone wrong and how it was caught.

## Common follow-ups
- "60% reduction — from what to what, measured how?"
- "What did your rollback procedure look like? Ever used it in anger?"
- "How did you handle secrets?"
- "Change management slows things down — when is that correct?" (great senior-signal question: risk-tiered changes)

## Missing knowledge to refresh
- [ ] K8s scheduling/eviction details (QoS classes: Guaranteed/Burstable/BestEffort)
- [ ] GitHub Actions (industry lingua franca; you know Jenkins) — use it on your side projects
- [ ] Helm basics — one-day exposure
- [ ] Blue-green vs canary tradeoffs with *stateful* trading services

## Notes template
```
### Mechanism:
What it guarantees / doesn't:
Failure mode when misused:
My prod example:
```
