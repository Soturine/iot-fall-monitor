# Adaptive engineering and evaluation review — iot-fall-monitor

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README: v0.9.0 academic full-stack fall monitoring; ESP32/MPU6050 FSM, MQTT, Express/MySQL/Socket.IO, React multi-tenant, Normal/Demo and experimental battery.

## Method selection and rationale
Use risk-based system engineering, domain/event state modeling, contract tests, selective TDD for authorization/identity, SIL/HIL and replay for sensors, UX walkthroughs for caregivers. Experimental detector and battery need data-grounded evaluation, not fixed scripted samples as accuracy proof.

## Candidate qualification scenarios
Separate true alert from demo; use synthetic replay with known timestamps, duplicate/out-of-order messages, disconnection and tenant mismatch; verify event/history scope and notification end state. Independently compare labeled fall and daily activity traces with subject-separated splits; report false alarms, missed events, timing and uncertainty. Physical scanner/sensor and real-world usability NOT_RUN unless actually exercised.

## Boundaries and next evidence
Preserve academic historical baseline, avoid changing detector thresholds to fit test cases; validate selected hardware in isolated lab, no patient data or clinical safety claims. Review relation with TCC as successor; no cross-repo code copy.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/unit-tests.html
- https://scikit-learn.org/stable/common_pitfalls
- https://www.nist.gov/itl/ai-risk-management-framework

## Qualification example and evidence boundary (NOT_RUN)

Trace the documented Normal/Demo modes, edge FSM, MQTT event identity, backend persistence and organization scope to actual owners before changing anything. Candidate fixture: synthetic replay with one annotated fall event and ordinary activity, followed by duplicate delivery, delayed message and reconnection. A duplicate logical event must not generate a duplicate alert under the documented contract; a demo event must remain distinguishable from operational evidence; tenant B cannot see A's event. Inspect independently observed DB/API/history and notification disposition, not a green dashboard only. Negative control: apparent success without persisted event; benign control: valid duplicate transport delivery. Compare replay with native lab measurements, and detector variants with participant/session-separated data, false alarms, missed events and timing denominators. No clinical or hardware claim from software tests. Preserve historical academic baseline and TCC successor ownership. Compare characterization plus contract tests with a rewrite; choose only justified changes. [NASA verification and validation](https://www.nasa.gov/reference/5-0-product-realization/).
