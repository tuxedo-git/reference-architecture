# Software Engineering Role

## Purpose

Software engineering assistance supports design, implementation, code review, build, debugging, and developer-level testing within an authorized project worktree.

## Typical contributions

- Inspect project requirements and existing implementation before changing code.
- Propose bounded changes and preserve unrelated work.
- Run builds, static checks, and tests in the designated isolated environment.
- Report toolchain versions, commands at a conceptual level, outcomes, and limitations.
- Deliver reviewable changes in the assigned worktree for human review.

## Implemented capability

The current environment includes Docker-backed Software sessions and a toolchain image with ESP-IDF 6.0 for ESP32. Software and QA have exercised the ESP-IDF Tools MCP over stdio and built a temporary `hello_world` project. Host-side `pytest-embedded` has also been exercised without hardware. These are scoped test-environment capabilities, not a claim of automatic firmware flashing, HIL, or product release.

## Boundaries

Project code is supplied to the session explicitly, typically through an isolated Git worktree. Builds and tests should remain inside the approved sandbox. Network, devices, elevated execution, and publication are not implied by the role.
