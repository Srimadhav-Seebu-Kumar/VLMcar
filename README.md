# VLMcar — Zero-Shot RC Car Research

**Status:** offline hobby RC-car research prototype · Python/FastAPI, Ollama, SQLite, embedded firmware source · Experimental, not validated for physical autonomy.

VLMcar studies the reliability of local vision-language inference in a small, closed hobby-robotics setting. The repository separates image processing and local inference from device integration, records experiment metadata, and supports hardware-free evaluation. Its main result is an evidence-oriented investigation of the limitations of small local vision models, rather than a claim of successful autonomous navigation.

**Use scope:** an unpowered, simulated or supervised hobby RC-car research environment, away from people, traffic and public spaces. It is not a road-vehicle, surveillance, defense, weapon, unattended navigation or operational safety system. The current evidence is insufficient to authorize powered autonomous operation.

## Engineering contributions

- Offline local backend with typed FastAPI interfaces and JSON schema contracts, an inference adapter and structured output parsing.
- Local SQLAlchemy/SQLite experiment records and frame artifact storage, including session, decision and error metadata for reproducibility.
- Hardware-free simulator and replay tools using the backend interface; versioned experiment prompts and test sources.
- A conservative stationary-default safety design and explicit emergency-stop concept. These are safeguards in the source, not a validated safety guarantee.
- Repository study of multiple local vision approaches and the limits of model confidence on synthetic scenes.

## Reported research evidence

| Historical experiment | Recorded outcome |
|---|---|
| V4 direct-model synthetic benchmark | 2 of 10 scenarios matched the expected output |
| V4 full-pipeline synthetic benchmark | 3 of 10 expected outputs matched; one error |
| V5 comparative synthetic study | Best reported non-VLM baseline: 7 of 10; no demonstrated reliable VLM navigation |

These historical results are restricted to the documented synthetic scenes and configurations. They do not establish model calibration, correctness on real scenes, or physical safety. The documented 90%+ objective was not achieved. No new benchmark or powered hardware test was run for this documentation refresh. See [research evidence and implementation status](docs/evidence-and-status.md).

## Architecture and repository map

```text
Synthetic / recorded research inputs
            │
Local FastAPI interface and typed schemas
            │
Local inference adapter, validation and safety-policy boundary
            │
Experiment trace and recorded output
```

| Path | Role |
|---|---|
| `backend/` | FastAPI service, contracts, inference boundary, storage, tests |
| `contracts/` | Shared JSON schemas |
| `simulator/` | Hardware-free experiment/replay tooling |
| `firmware/` | Hobby RC-car embedded implementation source; not physical validation |
| `tools/` | Environment checks and experimental tooling |
| `prompts/` | Versioned research inputs |
| `docs/` | Architecture, safety, testing and historical findings |
| `pyproject.toml`, `Makefile` | Python dependency and developer tooling |

## Developer entry points

Python 3.11+ and an isolated virtual environment. Existing development checks are declared in the Makefile: `make install`, `make lint`, `make typecheck`, `make test` and `make check-env`. Use an isolated, hardware-free development environment with non-sensitive inputs.

The repository includes local backend health checks and simulation tooling. Their presence is not evidence of passing tests; the current GitHub workflow is a placeholder. Read the [testing strategy](docs/testing.md) for test boundaries and [evidence register](docs/evidence-and-status.md) before interpreting a result. Do not use the current prototype for live physical actuation based on the historical reports.

## Documentation

- [Evidence and implementation status](docs/evidence-and-status.md) — verified source components, historical research outcomes, limitations and claims policy
- [Architecture](docs/architecture.md) — existing component boundaries and persistence model
- [API](docs/api.md) and [firmware notes](docs/firmware.md) — interface and embedded context
- [Safety model](docs/safety.md) — conservative design assumptions and experimental restrictions
- [Testing](docs/testing.md) and [simulation](docs/simulation.md) — historical test and hardware-free workflows
- [Research roadmap](docs/roadmap.md) — proposed evidence and quality gates
- [Historical V4 report](docs/findings/findingV4_eval.md), [historical V5 report](docs/findings/findingV5_accuracy_improvement.md) — point-in-time observations, not operational certification
- [ADRs](docs/adr/) — earlier architectural decisions
