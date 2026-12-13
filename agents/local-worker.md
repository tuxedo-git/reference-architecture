# Local Analysis Worker

## Purpose

A local analysis worker is an optional specialist profile for bounded tasks such as semantic extraction, text organization, or draft preparation using an approved local model endpoint.

## Interaction model

A requesting agent supplies a narrow task, authorized input, and expected output. The worker returns a result for the requester to verify against source material. Deterministic parsing, searching, calculations, and line-range retrieval should use local code where that is sufficient; a model is useful only for semantic work that calls for it.

## Data and authority boundaries

The worker does not own project decisions, diagnose engineering failures by default, approve evidence, or publish results. It should receive only the source material needed for the request. Delegation, endpoint access, data retention, and context limits are governed by the deployment's explicit policies.

## Implemented and optional status

A local worker profile and reusable log-query integration exist in the current environment. Deterministic read-only queries are independent of model inference. Model-backed analysis is an optional operational capability and must not be assumed available in every deployment or session. This public description intentionally omits internal prompts, private skills, model identifiers, and local service configuration.
