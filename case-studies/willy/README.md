# Embedded Firmware Engineering Case Study

This anonymized case study summarizes a representative embedded firmware workflow exercised in the Tux-edo environment. Project names, private paths, internal instructions, and customer-specific design details are omitted.

## Objective

Evaluate whether role-scoped engineering agents could support embedded software work while preserving repository isolation and distinguishing host evidence from physical-device evidence.

## Approach

- A human-selected project copy was provided through an independent Git worktree.
- Software used an isolated ESP-IDF 6.0 build environment.
- QA independently exercised the available build/test tools and reviewed evidence scope.
- A temporary ESP-IDF `hello_world` example was built through the stdio MCP workflow.
- A host-side `pytest-embedded` test exercised message capture and exact matching without a target board.
- A separate host-native review build and test run exercised the project's CMake/CTest path.

## Observed results

The temporary example build completed. The host-side embedded test passed. A separate native test run reported 92 passing tests in its reviewed snapshot. These results demonstrate that build and host test workflows can be integrated into role-scoped sessions.

## Limitations

No firmware was flashed and no physical target, sensor, actuator, or HIL setup was exercised in this case study. Host tests and native tests do not establish hardware behavior, safety, or release readiness. The test outcomes apply only to the artifacts and environment used at the time of verification.

## Service relevance

An implementation engagement can adapt the same pattern to a customer's MCU, SDK, repository, and acceptance process: establish an isolated toolchain, expose only required operations, have QA verify the effective session access, and document the exact boundary between host and hardware evidence. Hardware access requires separate risk controls and approval.
