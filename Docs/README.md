# AEGIS — Local-First Agentic AI Workbench

A modular Python prototype originated for SIH 2026. It separates an AI model’s reasoning from the deterministic controller that governs tool execution, workflow transitions, retries and approval gates.

**Status:** Ongoing MVP, not an enterprise-ready or security-certified product. The implemented vertical slices are spreadsheet computation and text-readable PDF approval-note generation.

**Start here:** [Execution Controller](../aegis/orchestration/controller.py) · [Workflow definitions](../aegis/orchestration/workflows.py) · [Capability Broker](../aegis/broker) · [Docker runner](../aegis/capabilities/run_code.py) · [PDF extraction](../aegis/capabilities/extract_document.py) · [Tests](../tests).

## What this project proves

The prototype demonstrates a local agentic workbench that can:

1. understand an employee's natural-language goal;
2. identify task intent and input modality;
3. select an appropriate workflow and capabilities;
4. automatically route model-dependent work through a provider-neutral model interface;
5. execute deterministic tools under a controlled Execution Controller;
6. observe execution results;
7. recover from bounded execution failures;
8. verify outputs;
9. generate real deliverables;
10. record execution events and support a local model-provider path.

The core design principle is:

> **LLM reasoning is probabilistic; execution must be deterministic and controlled.**

## Model-provider strategy

AEGIS uses a provider-neutral `ModelProvider` abstraction:

```text
AEGIS Agent → Model Router → ModelProvider
                         ├→ Local: Ollama / local endpoint
                         └→ Temporary API: development/testing only
```

The temporary API path is only for candidate-model evaluation when Colab/local serving is unavailable. Use synthetic or sanitized data only. OpenCode, if used during development for model access/testing, is not an AEGIS runtime dependency or a required coding agent.

## Demonstration workflows

### 1. Text-readable inspection report → approval note

```text
Text-readable PDF
→ PyMuPDF text extraction
→ Agent interpretation
→ Approval-note drafting
→ python-docx
→ Verification
→ Human approval
→ Final DOCX
```

### 2. Industrial statistics → computation → verified result

Example:

> From this month's equipment inspection readings, calculate the average measured thickness for each equipment item and identify which equipment has fallen below its minimum acceptable thickness.

```text
User request + Excel
→ Agent: computation + spreadsheet
→ Excel inspection
→ Agent determines computation
→ Coding Model
→ Python Sandbox
→ Observation
→ Agent correction if needed
→ Verification
→ Deliverable
```

### 3. Multimodal analysis (planned)

```text
Image
→ Vision capability
→ Local VLM
→ Agent interpretation
→ Result
```

The image/VLM workflow is an architecture goal, not a demonstrated MVP feature. Scanned-PDF OCR and local knowledge retrieval are also planned.

## Architecture

```text
User
 ↓
Gradio UI
 ↓
Agent
 ↓
Execution Controller
 ↓
Capability Broker
 ├── Model Plane
 ├── Tool Plane
 └── Knowledge Plane (planned)
 ↓
Observation
 ↓
Agent
 ↓
Verify / Retry / HITL / Deliver
```

### Agent

Handles:
- intent,
- modality,
- planning,
- semantic reasoning,
- observation interpretation,
- next-action proposal,
- drafting.

### Execution Controller

Handles:
- authoritative state,
- workflow transitions,
- action validation,
- retries,
- iteration limits,
- verification gates,
- HITL,
- capability invocation,
- completion.

### Capability Broker

Resolves capability names to implementations.

### Model Router

Prototype routing is deterministic and explainable.

Example:
```text
general reasoning → Agent Model
code generation   → Coding Model
visual reasoning  → Vision Model (planned)
```

## Prototype stack

| Component | Technology |
|---|---|
| UI | Gradio |
| Backend | Python |
| Agent | Configurable model provider; Qwen3-8B was a design candidate |
| Orchestration | Custom lightweight loop |
| Controller | Custom deterministic state machine |
| Broker | Python |
| Router | Deterministic Python |
| Model interface | Provider-neutral `ModelProvider` |
| Local serving | Ollama / local OpenAI-compatible endpoint |
| Temporary testing | Generic API provider, synthetic/sanitized data only |
| Scanned PDF OCR | Planned (not implemented) |
| PDF | PyMuPDF |
| Spreadsheet | openpyxl |
| Word | python-docx |
| PPT | Planned / not demonstrated |
| Sandbox | Docker `--network none` |
| Sessions | SQLite |
| Audit | Execution events and local audit records |

## Repository rules

[ARCHITECTURE.md](ARCHITECTURE.md)
- Stable system and implementation decisions.
- Read before changing architecture or implementation.

[DEV_LOG.md](DEV_LOG.md)
- Living implementation state.
- Read before every implementation task.
- Update after every meaningful task.

[requirements.txt](../requirements.txt)
- Prototype Python dependencies.

## Development model

The code is developed using coding agents such as Codex, Cursor, and Antigravity.

The repository is the source of truth.

Google Colab is the GPU execution environment.

Google Drive is persistent supporting storage for datasets, demo files, artifacts, and model/cache data where appropriate.

```text
Codex / Cursor / Antigravity
            ↓
       Git repository
            ↓
         Colab
            ↓
       GPU execution
```

Do not make application logic depend on Colab.

## Implementation strategy

Build deterministic infrastructure first, then add the probabilistic Agent. The provider boundary is established before real model integration so model access can move from mocks → Colab/local serving → RTX 5050/Ollama without changing application logic.

```text
Phase 0  Foundation + provider interfaces
→ Phase 1  State + Controller
→ Phase 2  Broker
→ Phase 3  Registry + Router + ModelProvider
→ Phase 4  Mocks + tests
→ Phase 5  Real Agent
→ Phase 6  Computation vertical slice
→ Phase 7  Document vertical slice (text PDF; scanned OCR planned)
→ Phase 8  Multimodal vertical slice (planned)
→ Phase 9  Sessions + UI
→ Phase 10 Audit + sovereignty evidence
→ Phase 11 Hardening + demo fixtures
→ Phase 12 Colab model validation
→ Phase 13 RTX 5050 deployment
```

The computation workflow is the first major end-to-end vertical slice because it exercises almost the complete architecture.

## Running

From the repository root, Python 3.10+ is required. Use a virtual environment, install the dependencies and run the automated tests first.

```bash
python -m venv .venv
# Activate the virtual environment for your OS
python -m pip install -r requirements.txt
python -m pip install -e .
python -m pytest -m "not manual"
```

For Docker-backed computation, build the sandbox image before running the workflow:

```bash
docker build -f Dockerfile.sandbox -t aegis-sandbox:latest .
```

Live model integration additionally requires a configured provider endpoint. See [config](../config), [scripts](../scripts) and [development log](DEV_LOG.md) for implementation-specific instructions. The Docker runner disables container networking and applies resource limits; that does not establish whole-system network isolation or a production security boundary.

The intended environments are:

- development: laptop;
- GPU execution: Google Colab;
- later local deployment: RTX 5050 8GB system.

## Scope discipline

This is a prototype. Persistent workflow checkpoints and crash-safe resumption, scanned-document OCR, retrieval, additional isolation hardening and UI polish remain roadmap items. Use synthetic or sanitized data with development/testing APIs.

Do not add production infrastructure such as Kubernetes, enterprise identity, Qdrant, LangGraph, OPA, Langfuse, gVisor, Firecracker, or production model-serving infrastructure unless a specific later task requires it.

The production architecture remains technology-replaceable. The prototype's job is to prove the logical interfaces and core behavior.
