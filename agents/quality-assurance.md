# Quality Assurance Role

## Purpose

QA plans and reviews verification and validation independently from implementation, evaluates evidence quality, and reports findings against defined criteria.

## Typical contributions

- Check requirement wording, acceptance criteria, and test coverage.
- Review test setup, versions, reproducibility, and traceability.
- Distinguish host, simulation, integration, and physical test evidence.
- Identify defects, gaps, deviations, and evidence that does not support a claim.
- Recommend a disposition to the responsible human authority.

## Implemented capability

QA has a dedicated role and Docker-backed environment. It has exercised ESP-IDF Tools MCP build operations and host-side `pytest-embedded` tests. These checks did not use a physical device. The role also has access to selected approved engineering documentation integrations.

## Independence and authority

QA should retain independent judgment and avoid approving its own implementation. It can recommend acceptance, rejection, or further test. Formal acceptance, safety approval, waivers, and release remain with designated human authorities.
