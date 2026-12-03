# M3 external dependencies — owner-specific handoff

Originally recorded 14 November 2026; reconciled 3 December 2026 against `origin/main` `bbb58a6091867fb55afb62860be1ff20da75dfa4`. Read-only/synthetic source qualification only; no Backend issue/message, service request, deployment, provider activation or policy activation was performed. Repository compatibility and passing host tests are not physical-device, live-backend, AI-provider/model, clinical, production, or formal approval evidence.

## Hussam — existing PSM/assistance live compatibility

Qualify in an explicitly authorized isolated environment using synthetic accounts. GET /personal-skin-model must retain schema_version2, contract_version personal-skin-model-2.0, derivation_version psm-v2.0, server generated_at, supported source categories, stable IDs and exact freshness states/latest_at/age_days. Confirm current doctor null/visibility semantics, patient ownership,401/403 cleanup, non-atomic snapshot consistency and source limits. Do not infer clearance from missing data.

Current new Flutter source consumes:
- daily_context: patient_reported days{id,date,unusual_conditions (Boolean or null),freshness}; yes/no/unknown remain distinct; no invented weather, cycle or unseen disclosures.
- routine: patient_reported configured entries{id,product_id,schedule,frequency,start_date,freshness}; historical_snapshots{id,entry_id,date,slot,status,recorded_at,configuration.product_id,category}; adherence deterministic_derived/source user_reported with window_days,expected_known_slots,reported_slots,completed_slots,unknown_slots,freshness,caveats. Missing slots remain unknown, never skipped.
- product_intelligence: deterministic_derived products{product_id,category,data_completeness,unknowns,freshness}; warnings{key,severity,explanation,confidence,evidence[].product_id,limitations}. Positive rule warnings are not comprehensive safety guarantees. Full product workflows remain separate.
- doctor: clinician_authored state/current_decision_visibility and explicit current_decision, record ID/recommendation/rationale/time/freshness. Missing or malformed source cannot clear a retained urgent warning; explicit supported null current decision can clear prior display. No fallback to older patient-visible history.

Freshness schema supports missing/fresh/stale/unknown; future timestamps must remain unknown. Frontend displays returned UTC calendar age without inventing a current clinical threshold. No client trend, score or causal calculation.

POST contextual assistance continues to send only message, with contextual-ai-1.0/context-1.0 response. Inferred points require genuinely grounded_ai configured/invoked/available provider metadata plus valid selected evidence references. Disabled/degraded/narrowed/safety_guard cannot masquerade as AI inference. Moderation remains optional and separate from clinical safety. Background frontend invalidation does not cancel an already sent provider request or prove it never ran; no automatic replay is introduced.

## Hussam + provider/clinical owner — AI qualification

Agent source reports model_status unavailable; CONTEXTUAL_AI_ENABLED defaults false. Future deployment must prove authorized provider identity/configuration, failure behavior, bounded grounding/citation selection, Safety/clinician precedence, privacy and clinically appropriate intended-use validation before any available inference claim. No request to enable production/provider or broaden the allowlist. Existing nonclinical broker confirmation and original-operation reconciliation stay unchanged; clinician request is not treatment execution.

## Backend/product future context scope

Current PSM includes patient-reported nullable unusual_conditions flag and routine/product/experiment/measurement sources. It does not expose independent weather/UV, complete longitudinal medication/hormone context or full conversational memory. If requested later, agree source identity, timestamp/freshness, missing/unknown semantics, ownership/consent/retention/deletion and clinically defensible limitations before defining an API. Do not manufacture a new universal PSM or memory endpoint. Current bounded Flutter presentation may mark oversize or malformed sources partial rather than silently presenting complete coverage.

## Amr — decisions reserved for product owner

Any durable conversational memory, proactive scheduler, new engagement cadence, new model tool or autonomous action requires separate explicit scope/retention/consent/authority approval. Current welcome-back uses established components and current GETs only; it does not diagnose absence, invent missed treatment or generate reminders. No new product approval is needed for the completed source corrections; these are future decisions.

## Amr / Salma — external qualification

Run actual Android/iOS background/foreground/termination, native privacy and accessibility journeys, including expired sessions, account switch, slow/partial PSM, new clinician guidance and uncertain operations. Independently review current warning precedence and clear stale labels. Synthetic tests cannot validate provider performance, clinical safety or production. Formal M3 closure remains external to this source validation and requires the authorized owners' actual review; no approval is inferred here.
