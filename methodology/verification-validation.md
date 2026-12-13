# Verification and Validation

Verification asks whether an artifact meets specified requirements. Validation asks whether it satisfies its intended use in the operational context. Agent-generated analysis may support either activity, but it does not independently confer acceptance.

## Evidence record

For each verification activity, record:

- Requirement or question and acceptance criterion.
- Artifact identity, source revision, and relevant configuration.
- Tool, tool version, environment, and procedure.
- Test level: document review, static analysis, host test, simulation, integration, or physical hardware.
- Observed result, evidence location, deviations, and limitations.
- Reviewer and human disposition where required.

## Verification ladder

```mermaid
flowchart TD
    D[Document and requirement review] --> S[Static and deterministic checks]
    S --> H[Host unit or integration tests]
    H --> I[Target build or simulation]
    I --> P[Physical system test, when authorized]
    P --> A[Human acceptance decision]
```

Not every project requires every level. A host test does not imply a target build; a target build does not imply a flashed device; a passing simulation does not prove physical behavior.

## Observed implementation examples

- Software and QA have used an ESP-IDF 6.0 MCP environment to inspect project status and build a temporary `hello_world` example.
- Software and QA have run `pytest-embedded` host-side tests using message capture and exact-match assertions without hardware.
- A native host build and CTest run passed 92 tests for a project review snapshot; this was host evidence, not hardware-in-the-loop validation.
- Mechanical created and reopened a simple FreeCAD solid and exported STEP after operator approval. Systems-modeling automation has exercised Capella and Python4Capella against a staged model copy.

These examples are implementation evidence, not universal product guarantees. Dates, project identifiers, local paths, and customer-specific artifacts are intentionally omitted.

## Independence and disposition

QA should have sufficient independence from implementation to challenge assumptions and evaluate evidence. QA may recommend acceptance or rejection. Formal acceptance, waiver approval, and release remain with the designated human authority.
