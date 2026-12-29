# ADR 0001 — Portable RTSP demonstration

Status: accepted for the public portfolio demonstration.

## Context

A public repository should let reviewers inspect the engineering design and reproduce behavior without access to company systems, cameras or customer data.

## Decision

Use OpenCV RTSP instead of proprietary recorder SDKs. Separate camera runtime, optional inference, configurable rules, API/preview and event storage; local JSON simplifies setup, PostgreSQL offers an alternative. YOLO is optional; preview does not establish that inference is running.

## Consequences and limits

No production deployment is implied. Use authorized test sources; require authentication, TLS, secret management, access control, evidence retention and privacy review before deployment. Tests use synthetic frames and temporary storage; they need neither live cameras nor model downloads.

## Verification

Run `python -m unittest discover -s tests -v` after installing `requirements-dev.txt`. The suite validates deterministic behavior; it is not a production performance, security or accuracy benchmark.
