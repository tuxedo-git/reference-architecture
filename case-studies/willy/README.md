# Willy Embedded Firmware Case Study

This case study retains the project label used by the existing directory. It is not anonymized. It summarizes selected integration and verification evidence already recorded for the Tux-edo implementation without adding project design details, private paths, or internal instructions.

## Purpose

The work evaluated whether role-scoped engineering sessions could invoke embedded development and test tools while keeping host checks distinct from physical-device verification.

## Integration checks

- **ESP-IDF Tools MCP:** Software and QA accessed the stdio MCP server in their engineering environment. A temporary ESP-IDF `hello_world` example was built. This validates tool integration and a basic toolchain path; it is not a build result for the Willy firmware.
- **`pytest-embedded`:** Software and QA exercised a host-side test using message capture and exact matching without a target board. This validates fixture/plugin integration in a host test; it does not execute Willy firmware or prove embedded behavior.

## Project-specific host result

A separate native CMake/CTest run was performed against a Willy review snapshot and reported 92 passing tests. This is a project test result for that source snapshot and host environment. It is not evidence of flashing, hardware-in-the-loop behavior, physical safety, or release acceptance.

## Scope and limitations

No firmware was flashed and no physical target, sensor, actuator, or HIL setup was exercised in the checks summarized here. Results apply only to the recorded artifacts and environment at the time of execution. They do not establish current branch status or customer acceptance.

## Service relevance

The pattern can be adapted to another embedded project by provisioning an authorized project context, validating each tool from its intended role, preserving test evidence, and stating whether a result covers integration, project code, simulation, or physical hardware. Hardware access requires separate risk controls and authorization.
