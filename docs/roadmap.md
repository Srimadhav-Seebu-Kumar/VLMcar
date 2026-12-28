# Research roadmap — VLMcar

**Scope:** offline, hardware-free toy-robotics research and software quality. The evidence limits and use restrictions in [evidence and implementation status](evidence-and-status.md) apply to every milestone. Nothing below is a claim of implementation, model improvement, powered hardware safety, or permission for operational autonomy.

| Milestone | Status | Proposed deliverables | Acceptance evidence |
|---|---|---|---|
| P0 — Reproducible baseline | Planned | Versioned software environment and a clear inventory of historical experiment artifacts; document unavailable runs and conflicting labels. | Each reported result maps to a named commit, experimental configuration, dataset and recorded artifact. Missing evidence is explicitly labelled. |
| P1 — Software quality gate | Planned | Replace placeholder CI with ordinary lint, type and isolated software-test reporting. | Reproducible test reports tied to the commit, including failures, skips, and environment. No powered hardware or network model dependency in the CI test path. |
| P2 — Evidence integrity | Planned | Document test fixture provenance, input permissions, artifact retention and trace completeness; add documentation for reproducibility and reporting. | Review confirms that synthetic fixtures and traces contain no personal or restricted data and that model/experiment versions are recorded. |
| P3 — Research analysis | Planned | Publish a neutral report of historical synthetic results, errors, calibration limitations and confidence intervals where justified. | Counts and denominators are reproducible from retained records; unsuccessful and unavailable runs are represented; no generalization to physical operation. |
| P4 — Independent safety review | Not established; mandatory before considering any change in use | Document limitations, operating boundaries and safety-review requirements. Seek appropriate independent review before any proposed physical evaluation. | Independent review of the complete system and operating environment, with documented no-go decision unless requirements are satisfied. |
| P5 — Portfolio presentation | Planned | Curate read-only architecture and evidence summaries, synthetic screenshots and reproducibility metadata. | Reviewer can trace every factual claim to code or recorded evidence and distinguish goals from results. |

The project does not have a release goal for autonomous use in public spaces, surveillance, road vehicles, or any defense or weapon application. Keep the research evaluation hardware-free; no performance or safety claims should be inferred from the existing 10 synthetic scenes.
