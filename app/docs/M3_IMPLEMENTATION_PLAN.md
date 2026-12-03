# M3 implementation checkpoint — historical plan (14 November 2026)

> Historical planning record. The base and PR-state statements below describe the original implementation context and are not current repository status.

The original base was `b995873f2b76e0c37a08f23fbf40322174aba6fe`. At that time PR6–11 were treated as separate stacks. On 3 December 2026 PR12 was reconciled by a normal ancestry-preserving merge with `origin/main` `bbb58a6091867fb55afb62860be1ff20da75dfa4`; reconciliation commit `7733d01ca73de30ecf1d918ac46aa0074376690a` has parents `a467bc533bf35966c4598da023eaf4835a703d03` and `bbb58a6091867fb55afb62860be1ff20da75dfa4`. Current main already incorporates the relevant later Flutter work, including active Actions workflows. Return experience remains scoped to the existing PSM route, not a duplicate Home priority engine.

Historically, the canonical Master Plan v1 was read from PR10 before that work reached main, together with app/AGENTS.md and the PSM2/contextual-assistance contracts. Current compatibility was rechecked against the reconciled main contracts.

Demonstrated gaps to close:
1. Supported daily-context, routine and product projection absent from PSM presentation; add bounded typed read-only source sections, partial failures independent of Safety.
2. Backend unknown freshness state rejected; source age/latest/finding freshness not displayed. Preserve server labels, never calculate clinical freshness locally.
3. Clinician snapshot lost when PSM refresh fails, despite independent urgent recommendation. Retain explicitly stale warning only within original session; current clinical readback separate. Surface snapshot above lower-priority evidence; never authorize from cache.
4. Open PSM route does not refresh on resume; implement invalidation and bounded welcome-back status with no missing-day inference or scheduler. Preserve safety warnings and user choice; no autonomous action.
5. Assistance permits inferred_points with non-grounded provider mode and ignores contradictory metadata. Validate source claims, retain moderation as separate nonclinical metadata; no provider activation.
6. PSM/assistance widget identity reuse and assistance background responses can retain superseded private content. Rebind controllers, fence late responses, clear assistance snapshot on background with no automatic POST replay.

Tests: real parsers/controllers/widgets, malformed/partial/future source metadata, stale retained warnings, resume/expiry/switch/dispose/rebind, no auto assistance resubmit, narrow200%light/dark/reduced motion. Full relevant/full suite/analyze and disposable M1/M2/F8 compatibility. No Backend/native/Tester/provider/policy changes or live services. No broadened Agent allowlist.
