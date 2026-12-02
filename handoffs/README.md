# Handoffs

Context handoffs between agent sessions (a mandate, a resumption state, an operational history). Most handoffs are written in French.

- `e2e-async.md`: living record of the asynchronous E2E track (batches 1 to 5), working rules learned and open items. Entry point for any follow-up.
- `load-ramp.md` and `load-ramp-prompt.md`: platform load testing track (load ramp, platform bottlenecks). The handoff gives the state verified on 2026-11-08; the prompt is pasted at the start of a fresh session.
- `montee-en-charge-300.md`, `montee-en-charge-vague1.md`, `montee-en-charge-vague2.md`, `montee-en-charge-froid.md`: follow-up of the load track toward 300 req/s (night of 2026-11-09, before wave 1, after the partial wave 2, then cold start, realistic ramp, post-processor shutdown and writes on 2026-11-10). Each one names the handoff it follows.
- `montee-en-charge-rollout-prompt.md`: prompt for the sub-agent that rolls a published npm change out to the service repositories (load track, phase 1).
- `live-events-review-prompt.md`: prompt for a read-only design review of the live events feature, before implementation.
- `job-outbox-status-and-security.md`: job status path (job_audit to post-processors) fixed end to end on 2026-12-02 (bugs A, B, C), gateway and ms-user security fixes, checks and follow-ups left.
- `archive/`: mandates, launch prompts and resumption states of finished batches (batch 3: account deletion; batch 4: storage and saga reliability). Read-only, for the decision history.

A new track adds its handoff here, then moves it to `archive/` when it is closed.
