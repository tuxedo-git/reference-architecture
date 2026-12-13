# Mechanical Engineering Role

## Purpose

Mechanical engineering assistance supports CAD automation, parametric geometry, mechanical analysis, and review of project artifacts.

## Typical contributions

- Inspect the selected model and preserve its existing structure and references.
- Prefer editable parametric artifacts where appropriate.
- Run requested geometry operations and verify recomputation and exported products.
- Record assumptions, units, material or boundary conditions, and analysis limits.

## Implemented capability

The current environment has a FreeCAD bridge for a session-owned worktree. It stages the selected CAD directory, runs FreeCAD, and returns validated output files after an explicit operator approval. A simple parametric solid was saved, reopened, and exported to STEP in a migration verification.

## Boundaries

The bridge's staging directory is not a Python sandbox: host execution runs with operator permissions and remains approval-gated. Mechanical results do not establish structural safety, manufacturability, or physical performance unless the relevant analysis and validation are separately performed.
