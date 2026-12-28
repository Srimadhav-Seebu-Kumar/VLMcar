# VLMcar — research evidence and implementation status

**Source reviewed:** main at `51cd699f0a036e7d958e4a0814c1147bb0789be0` (2026-12-28 documentation audit). No new tests, benchmark runs, model downloads, or powered hardware trials were performed.

## Research question and boundaries

Can a local vision-language inference service provide useful, reproducible observations on a small hobby RC-car research task? The project explores this in simulation and static scenes. It is not an autonomous driving product and is not intended for use on public roads, near people, surveillance or defense/weapon applications.

The strongest evidence is the documented failure analysis and the separation between model prediction, validation and experiment records. Model-design changes and physical autonomy are not the subject of this documentation release.

## Implementation map

| Component | Status | Evidence | What it establishes |
|---|---|---|---|
| Local Python backend | Implemented source | `backend/app/main.py`, `backend/app/api/` | FastAPI application and interface wiring |
| Typed contracts and parser | Implemented source | `contracts/`, `backend/app/schemas/`, `backend/app/services/inference/` | Validation structure and structured-output integration |
| Local inference provider adapter | Implemented source | `backend/app/services/inference/ollama_native.py` | Local provider integration, not model quality |
| Research record persistence | Implemented source | `backend/app/services/storage/models.py`, `backend/app/services/storage/` | SQLAlchemy model for sessions, frames, decisions, telemetry and errors |
| Simulation and replay tooling | Implemented source | `simulator/` | Hardware-free experiment workflow |
| Unit and integration test sources | Present, run not revalidated | `backend/tests/`, `pyproject.toml` | Tests exist; no fresh passing result reported |
| Embedded firmware source | Present, physical adequacy unverified | `firmware/`, `docs/firmware.md` | Embedded code exists; not physical autonomy evidence |
| Automated CI | Placeholder | `.github/workflows/placeholder.yml` | No active passing automated quality gate established |
| Physical autonomy / reliable real-world navigation | Not established | Historical [V4](findings/findingV4_eval.md) / [V5](findings/findingV5_accuracy_improvement.md) | Existing synthetic study is insufficient |

## Historical reported results

The repository contains a 10-case synthetic-scene study and JSON artifacts under `docs/findings/`. Its reports describe a local-model benchmark from March 22, 2026:

- [V4](findings/findingV4_eval.md): direct predictions matched 2/10 expectations and the full pipeline matched 3/10, with one backend error. The full-pipeline number should not be characterized as improved navigation reliability.
- [V5](findings/findingV5_accuracy_improvement.md): best reported comparative score was 7/10 for a conventional baseline, not a VLM navigation result. The report's reported outcomes did not meet its stated 90%+ target.
- One candidate model was not evaluated because its download failed, despite a broad completion label in the historical V5 report.
- Model confidence was not demonstrated to be calibrated. Different configurations and latency numbers should not be directly generalized beyond the recorded setup.

The small synthetic dataset was not a representative independent real-world test set. No new independent reproduction, physical test or externally validated safety assessment is in scope. A stationary-default policy is a design and software control, not proof of physical safety.

## Evidence reporting format

When documenting research results, record the exact commit, experiment date, dataset size and provenance, model and runtime version, hardware environment, configuration version, evaluation metric, failures and the raw output artifact. Distinguish reported historical results, newly reproduced results and proposed evaluation criteria. Never substitute a target percentage or simulated result for physical operation evidence.

Only non-sensitive, approved research artifacts may be recorded. The prototype remains a controlled, hardware-free research system; do not promote it for autonomous operation.

## Portfolio statement

Implemented an offline vision-language research stack featuring typed backend contracts, local inference integration, SQLite experiment traces, simulator/replay tooling and a documented small synthetic evaluation. The research surfaced substantial model and confidence limitations. This is research software, not a claim of verified autonomous driving.
