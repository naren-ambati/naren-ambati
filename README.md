# Naren Ambati

I build small, independent open-source tools that verify a claim against evidence and refuse to say green otherwise. Each one targets a place where infrastructure or code is trusted on someone's word.

| Project | What it does |
|---|---|
| [pr-rla](https://github.com/naren-ambati/pr-rla) | Risk-limiting audits for code that reached your default branch without human review: sample a few dozen PRs and direct pushes, deep-review them, and certify a bounded defect rate with tamper-evident, publicly seeded proof. |
| [mel-check](https://github.com/naren-ambati/mel-check) | Minimum-Equipment-List tests for services: declare each dependency GO / GO-IF / NO-GO, and mel-check fault-injects it through docker compose and toxiproxy, failing CI when the real behaviour disagrees with the declaration. |
| [TripCurve](https://github.com/naren-ambati/TripCurve) | Checks that the timeouts between your infrastructure layers are ordered correctly, with every default sourced and measured. |
| [Crankpath](https://github.com/naren-ambati/Crankpath) | Black-start planner and cycle finder for GitOps estates: reads a Flux or Argo CD repo with no cluster, renders Helm and Kustomize, and reports dependency cycles, cold-start reachability and an ordered restoration plan. |
| [kube-tagout](https://github.com/naren-ambati/kube-tagout) | Lockout-tagout for cluster automation during incidents: pauses Argo CD, Flux, HPA, KEDA and CronJobs in manager-chain order, records who locked what and why, verifies the isolation, and restores the exact prior state. |

All five are Apache-2.0, tested end to end with real runs, and documented with screenshots of those runs. Issues and pull requests are welcome on each repository.
