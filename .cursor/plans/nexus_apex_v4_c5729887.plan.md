---
name: NEXUS APEX v4
overview: "Build NEXUS_v4_APEX as a sibling to NEXUS_v3 — a 25-engine elite web architecture (3 META + 22 domain + 4 operator). Covers all 16 Detailed_Info.md modules + 6 future-defining engines + 27 first-in-history innovations. External-repo strategy uses three explicit buckets, with bmad-method split across two: (A) Plugin Wrappers — NEXUS soft-depends on real installable tools (caveman npm, code-review-graph pip, claude-capsule-kit npm) and orchestrates them via contracts with NEXUS-native fallbacks; (B) Pattern Absorptions — NEXUS implements natively, inspired by hermes-agent (self-improvement loop) + pretext (measurement principles) + get-shit-done (5-stage flow) + bmad-method Layer 2 (infrastructure patterns: 30-rule validator catalog, round-trip compression validation, TOML override layer, adversarial+edge-case reviewers, checkpoint-preview, advanced elicitation, shard-doc, index-docs, persistent-facts, activation-prepend/append/on-complete hooks, OLD/NEW/Rationale proposal display, change-scope tags, blocking proposals, proposal-effectiveness reconciliation, step-file architecture); (C) Conflict-Avoided — bmad-method Layer 1 (12 named personas, 4-phase methodology, 34+ guided workflows, agent menu codes, module marketplace) is a competing orchestrator that NEXUS does NOT adopt — that slot stays NEXUS-native. The 27 innovations: Contract-First Pipeline, Provenance Trail, Confidence Tiering, Single-Command Quality Gate, Glyph-Compressed Rules, Token-Budget Headers, Adaptive Modes (formal L1/L2/L3 progressive disclosure), Engine Genome, Failure-Mode Encyclopedia, Anti-Pattern Library, Stack Lock File, Project Maturity Heat-Map, Reasoning Trace Format, ANTI-SLOP Doctrine, HERMES Self-Improvement Loop (with elicitation-method library + OLD/NEW/Rationale + Approve/Edit/Skip menu + scope-tags + blocking + effectiveness tracker), Style Reference Pack, Engine Modularity (4-layer merge), Project Memory (with critical-implementation-rules section), Caveman-Compressed Memory Logs, 6 Lifecycle Hooks, Specialist Subagents Layer (with diversity-of-thought doctrine + adversarial/edge-case/editorial-prose/editorial-structure reviewers), Tree-sitter Code Graph, Verify-Work UAT (5-step concern-ordered review with 5-button Approve/Edit/Skip/Rework/Discuss menu), Backlog/Seeds/Threads, Engine Customization Layer (per-engine YAML overrides + persistent-facts + 3 lifecycle hook arrays), Two-Pass Contract Validator (deterministic + inference, 30 rules including STEP-08/09/10 step-file architecture), Lossless Compression Proof (round-trip reconstruction). Anti-bloat policy: innovations 1-8 are Tier-1 CORE (always on), 9-27 are Tier-2/3 opt-in via nexus.installed.yaml. Plus META utility 0P_PLUGINS handles install/health/contract-adapt for Bucket-A plugins with graceful fallback to NEXUS-native lite implementations."
todos:
  - id: scaffold
    content: "Scaffold NEXUS_v4_APEX/ folder structure (3 META engines + 1 META utility 0P_PLUGINS + 22 domain + 4 operator engines + scripts/ + tests/ + _style-reference/ + 00_CORE/graph/ + nexus.custom/). Write EXECUTIVE_SUMMARY.md (1 page — addresses R1), README.md (sharpened positioning per R5: contract-first web meta-tool; explicit Bucket-C statement that NEXUS does NOT compete with BMAD Layer 1; explicit Bucket-B' statement that NEXUS absorbed BMAD Layer 2 patterns natively), ENGINE_CHEATSHEET.md (1-page table — addresses R10), APEX_BLUEPRINT.md, CONVENTIONS.md (glyphs + confidence tiers + contract format + reasoning trace + maturity rubric + all 27 innovations + tier policy + caveman levels + plugin-vs-pattern-vs-conflict doctrine + L1/L2/L3 progressive disclosure + 4-layer customization merge + 27-rule validator catalog summary), CHANGELOG.md (with 'Pattern provenance' section attributing Bucket-A plugin authors and Bucket-B/B' pattern sources including BMAD Layer 2), plus 8 example files: nexus.lock.yaml.example, nexus.standards.yaml.example, nexus.installed.yaml.example (with plugins: section), nexus.installed.user.yaml.example (gitignored; innovation #17 4-layer merge), nexus.project.yaml.example (caveman-compressed examples + critical-implementation-rules section per innovation #18), tier-policy.yaml (locks Tier 1/2/3 per innovation — addresses R2; #25/#26 default Tier-2, #27 Tier-3), plugin-registry.yaml.example (lists Bucket-A plugins + version pins + adapters + fallback), nexus.custom/03_PALETTE.example.yaml + nexus.custom/03_PALETTE.user.example.yaml (sample sparse override pair per innovation #25)"
    status: pending
  - id: style_reference
    content: "Build _style-reference/ exemplar pack (innovation #16): adapt user's ux_ui_rules.md as ux-ui-rulebook.example.md, plus tokens-color/tokens-type/csp/lighthouse-budget/prd/pillar-cluster/llms-txt/ai-crawler-allowlist/pre-delivery-checklist examples. README.md explaining how engines reference exemplars in frontmatter"
    status: pending
  - id: meta_layer
    content: "Build META LAYER (all 3 engines + 1 utility FULLY — SKILL+genome+capability+customize.yaml+contracts+resources+templates+_subagents+test): 00_CORE (orchestration brain · 13-phase flow including 5-step concern-ordered verify-work UAT · routing matrix · complexity + maturity scoring · mode selection L1/L2/L3 · graceful fallback for missing engines · lifecycle hook dispatcher · graph/ adapter per innovation #22 · resolve-customization.mjs per innovation #25 · validator-rules.md catalog per innovation #26 · sequential routing only, no Party Mode · 480 tk hard cap pro mode · lazy-loader for Tier 2/3 — addresses R4), 0A_ANTISLOP [innovations #14 + #20 + #21 BMAD-derived subagents] (hard-blocks + standards + anti-mocking + 6 lifecycle hooks SessionStart/PreToolUse/PostToolUse/PreCompact/SessionEnd/Stop + path-traversal-prevention + prompt-injection-scanner + scope-reduction-detection + per-agent isolation + strictest lint/tsconfig + docker-compose.test-real + subagent-output-budget gate per R12 + no-bmad-layer1-shape gate per R11 + 4 NEW subagents under _subagents/: adversarial-reviewer (10-issue min) + edge-case-hunter (path-tracing JSON) + editorial-prose-reviewer (Microsoft Style Guide 3-column) + editorial-structure-reviewer (CUT/MERGE/MOVE) + diversity-of-thought doctrine in resources/subagent-doctrine.md), 0H_HERMES [innovations #15 + #24 nudge + #27 reconstructor subagent + BMM round-2: OLD/NEW/Rationale display + Approve/Edit/Skip menu + scope-tags + blocking + effectiveness-tracker] (8-step proposal lifecycle · explicit unified-diff format alongside human-readable OLD/NEW/Rationale block · per-proposal user approval via 5-button menu (Approve/Edit/Skip/Reject/Discuss) · scope: minor|moderate|major tag on every proposal · blocking: true flag for critical-path proposals that re-surface every SessionStart until resolved · audit log every applied edit · revert-with-one-command · narrow edit boundaries · seed-trigger evaluator · periodic skill-promotion nudge · Honcho-style user model · baseline-improvements.yaml seeded from 6 Bucket-A/B reference repos — addresses R7 · Tier-D+R proposal filter default per R14 · elicitation-method library in resources/elicitation-methods.md · reconstructor subagent under _subagents/ for innovation #27 round-trip validation · STEP-04 halt-before-approval rule · NEW BMM-derived: contracts/effectiveness-tracker.yaml reconciles applied proposals against next-5-sessions, computes verdicts (completed/in-progress/not-addressed) and auto-queues promotion proposals at score ≥0.8 + revert proposals at ≤0.3 — closes the learning loop), 0P_PLUGINS utility (plugin-registry.yaml + 3 adapters: caveman/cgr/cck + 3 native lite implementations + health.mjs at session start + version-pin enforcement + [plugin-fallback] log entry on miss — addresses R17)"
    status: pending
  - id: memory_promotion
    content: "Promote 90_MEMORY to MEMORY-LAYER (innovations #18 + #19 + #24 + #27): owns nexus.project.yaml read/write (incl. critical-implementation-rules section per BMAD Layer 2) + .nexus/memory.db (SQLite + FTS5 per CCK pattern) + .nexus/graph.db (per innovation #22) + session-handoff.md (caveman-compressed) + user-model.yaml (Honcho-style) + validation-report.md (per innovation #27 round-trip). Every engine reads project context (incl. critical-implementation-rules) on activation; appends decisions/gates/tokens on completion via PostToolUse hook (caveman-compressed); conflict detection (NEVER silent overwrite); seeds/todos/threads management; round-trip validation hook. Build full footprint: SKILL+genome+capability+customize.yaml+contracts(project-state.schema.json, decision-log.schema.json, seed.schema.json, thread.schema.json, validation-report.schema.json)+resources(read-write-protocol/conflict-detection/git-tracking/failure-modes/anti-patterns/caveman-glossary.yaml/thread-summary/critical-implementation-rules-philosophy)+templates(nexus.project.yaml template per project type — saas/ecommerce/portfolio/dashboard/landing/content + caveman-compressed example + validation-report template)+_subagents/(context-librarian, context-manager, session-summarizer)+test"
    status: pending
  - id: intel_layer
    content: "Build INTELLIGENCE LAYER fully (SKILL+genome+contracts+resources+templates+test per engine): 01_FORGE (deepened with M01 — JTBD/IA/nav-decision-tree/friction/progressive-disclosure/form-ux/content-hierarchy + claude-md generator) and 02_INSIGHT [NEW] (event taxonomy/privacy-first/CRO/CTA psychology/A-B testing)"
    status: pending
  - id: design_system
    content: "Build DESIGN SYSTEM LAYER fully: 03_PALETTE [NEW] (OKLCH/harmony/cultural/shadow/gradient/border-radius/data-viz), 04_TYPE [NEW] (modular scale/fluid clamp/font pairing 60+/font loading/reading comfort/kerning/variable axes), 05_MOTION (deepened with 12 principles/View Transitions/Intersection Observer/parallax/stagger)"
    status: pending
  - id: interface_layer
    content: "Build INTERFACE LAYER fully: 06_LAYOUT (full viewport unit ref svh/lvh/dvh/cqw + named zones Micro-Ultra + orientation + foldable + print + high-DPI), 07_COMPONENTS [NEW] (3-tier tokens + anatomy + state-mgmt tree + slot architecture + error/loading state design), 08_A11Y [NEW] (WCAG 2.2 AA + POUR + keyboard nav + focus mgmt + 12 ARIA patterns + live regions + axe in CI)"
    status: pending
  - id: engine_layer
    content: "Build ENGINE LAYER fully: 09_BUILD (Next 15 RSC + commerce-Stripe-deep + email + i18n + monorepo), 10_API [NEW] (REST/GraphQL-security/tRPC/versioning/error-envelope), 11_DATA (3NF + indexing strategy + N+1 + DataLoader + sharding + connection pool), 12_SYNC [NEW] (realtime decision tree + CRDT + local-first + offline queue + background jobs + webhook reliability), 13_AI (deepened), 14_EVAL [NEW] (golden sets + LLM-as-judge + hallucination + prompt versioning + cost routing)"
    status: pending
  - id: harden_layer
    content: "Build HARDENING LAYER fully: 15_SECURE [NEW] (full 11-layer model — DNS/network/TLS/headers-CSP/gateway-WAF/auth-JWT-ABAC/input-validation/9-step file upload/data-encryption/infra-vault/audit-log), 16_PERFORM [NEW] (CWV deep + image pipeline + JS bundle + CSS delivery + multi-layer caching + rendering decision + edge + Speculation Rules + Web Workers + WASM), 17_GOVERN (slimmed debug + GDPR DSAR + retention enforcement), 18_TEST [NEW] (Testing Trophy + static analysis strict + visual reg + a11y CI)"
    status: pending
  - id: deliver_layer
    content: "Build DELIVERY LAYER fully: 19_SHIP (CI pipeline + blue-green/canary + IaC Terraform/Pulumi + immutable infra + secrets vault + feature flags as killswitch + rollback doctrine), 20_OBSERVE [NEW] (three pillars + OpenTelemetry + RUM CrUX + synthetic Checkly + Sentry + PII scrubbing + SLO design + anomaly detection)"
    status: pending
  - id: growth_layer
    content: "Build GROWTH LAYER fully: 21_SEO (crawl budget + sitemap-index + URL architecture + hreflang international + pillar-cluster + keyword cannibalization + content freshness + schema.org per page type), 22_GEO (AI crawler ecosystem + opt-in/out strategy + citation architecture + question-first + definition density + data originality + AEO + entity establishment + llms.txt)"
    status: pending
  - id: operator_layer
    content: "Migrate OPERATOR_LAYER from v3 with contracts added: 90_MEMORY, 91_PORTFOLIO, 92_FREELANCE, 93_MOBILE (clearly marked native-only)"
    status: completed
  - id: scripts
    content: "Write scripts/ (full CLI surface — no party.mjs, no next.mjs, no engine-new.mjs, no bmad-* names): audit-tokens.mjs · nexus-gate.mjs · validate-contracts.mjs (innovation #26 Pass 1, 14 deterministic rules, JSON output, --strict) · validate-contracts-inference.mjs (innovation #26 Pass 2, 13 inference rules, on-demand) · score-maturity.mjs · plan-session.mjs · antislop-watch.mjs · hermes-reconcile.mjs · hermes-review.mjs (5-button Approve/Edit/Skip/Reject/Discuss menu — BMM-derived) · hermes-revert.mjs · hermes-audit-log.mjs · hermes-nudge.mjs · hermes-effectiveness.mjs (innovation #15.9 BMM-derived — list/show/window-open/eligible verdicts) · hermes-block.mjs (innovation #15 BMM-derived — manually flag a proposal as blocking) · project-memory.mjs · engine-list.mjs · engine-install.mjs · engine-uninstall.mjs · engine-deps.mjs · engine-describe.mjs · plugin-install.mjs (delegates to 0P_PLUGINS) · plugin-uninstall.mjs · plugin-health.mjs · plugin-list.mjs · compress.mjs (via caveman adapter or native lite) · round-trip-validate.mjs (NEW innovation #27 — spawns reconstructor subagent, semantic-diffs, fix-pass max 2) · customize.mjs (NEW innovation #25 — interactive override authoring, show-diff, reset) · shard.mjs (NEW BMAD Layer 2 — split markdown by ## headers, generate folder + index, options delete/archive/keep) · index.mjs (NEW BMAD Layer 2 — auto-generate folder index with 3-10 word descriptions per file) · stats.mjs · shrink.mjs · graph.mjs (via cgr adapter or native lite) · verify-work.mjs (innovation #23 5-step concern-ordered: orientation → walkthrough by concern → detail-pass tagged auth/schema/security → testing manual observations → wrap-up) · discuss-phase.mjs · forensics.mjs · seed.mjs · todo.mjs · thread.mjs · subagent.mjs · crew.mjs · health.mjs (memory-staleness check per R8 + plugin-health) · lib/ (glyphs, parse-genome, parse-capability, parse-customize, contract-chain, project-state-merge, caveman, treesitter, lazy-load per R4, yaml-merge per R15, decide-use-graph per R13, plugin-adapter-loader per R17, resolve-customization per innovation #25, validator-rules per innovation #26)"
    status: pending
  - id: tests
    content: "Write tests/: all-engines-have-genome.test.mjs · all-engines-have-capability.test.mjs · all-engines-have-customize.test.mjs (innovation #25 every engine declares overridable surface) · contract-chain-no-orphans.test.mjs · token-budgets-respected.test.mjs · glyphs-consistent.test.mjs · antislop-hooks-installable.test.mjs · antislop-6-lifecycle-hooks-fire.test.mjs · antislop-prompt-injection-detected.test.mjs · antislop-path-traversal-blocked.test.mjs · antislop-scope-reduction-detected.test.mjs · hermes-feedback-schema-valid.test.mjs · hermes-edit-boundaries-enforced.test.mjs · hermes-revert-roundtrip.test.mjs · hermes-seed-trigger-evaluation.test.mjs · hermes-baseline-improvements-loaded.test.mjs (R7 — day-1 HERMES has proposals) · hermes-elicitation-method-applied.test.mjs (innovation #15 BMAD-derived deepening) · hermes-step04-halt-before-approval.test.mjs · hermes-old-new-rationale-display.test.mjs (innovation #15.4-bis BMM-derived — every proposal renders OLD/NEW/Rationale block alongside unified-diff) · hermes-approve-edit-skip-menu.test.mjs (innovation #15.4-bis BMM-derived — 5-button menu rendered, Edit opens $EDITOR, Skip defers without rejecting) · hermes-scope-tag-required.test.mjs (innovation #15 BMM-derived — every proposal carries scope: minor|moderate|major) · hermes-blocking-proposal-resurfaces.test.mjs (innovation #15 BMM-derived — blocking: true proposals re-surface every SessionStart until Approved or Rejected; Skipped does not clear) · hermes-effectiveness-reconciliation.test.mjs (innovation #15.9 BMM-derived — fixture: apply proposal then run 5 mock sessions touching same file/symptom, assert tracker records each, computes verdict, queues promotion if score ≥0.8) · hermes-effectiveness-promotion-eligible.test.mjs (innovation #15.9 — score ≥0.8 + window complete triggers DEFINITIVE promotion proposal) · hermes-effectiveness-revert-eligible.test.mjs (innovation #15.9 — score ≤0.3 + window complete triggers revert proposal) · style-reference-loadable.test.mjs · project-memory-conflict-detection.test.mjs · project-memory-3way-merge.test.mjs (R15) · project-memory-critical-implementation-rules-loaded.test.mjs (innovation #18 BMAD Layer 2-derived auto-loading) · engine-modularity-graceful-degradation.test.mjs · engine-modularity-4layer-merge.test.mjs (innovation #17 BMAD-derived) · engine-overrides-merge.test.mjs (innovation #25 — sparse override 4-layer merge correctness across scalar/array/keyed-array) · engine-overrides-locked-fields.test.mjs (innovation #25 — locked fields error if present in any custom file) · engine-overrides-sparse-not-full-copy.test.mjs (innovation #25 — overrides should only carry changed fields) · engine-overrides-persistent-facts-loaded.test.mjs (innovation #25 BMM-derived — file: prefix loads file contents, plain strings load verbatim, 2k token cap enforced per entry) · engine-overrides-activation-hooks-fire.test.mjs (innovation #25 BMM-derived — activation-steps-prepend runs before SKILL activation, on-complete only on success) · engine-overrides-on-complete-skipped-on-error.test.mjs (innovation #25 BMM-derived — on-complete hooks skipped if engine errors or user aborts) · validator-30-rules.test.mjs (innovation #26 — every rule fires on a fixture with the violation, every rule passes on a fixture without; up from 27) · validator-pass1-deterministic-fast.test.mjs (innovation #26 — Pass 1 runs in <2s on full codebase, no LLM calls) · validator-pass1-skips-rules-already-passed.test.mjs (innovation #26 — Pass 2 skips what Pass 1 already verified) · validator-severity-tiering.test.mjs (CRITICAL/HIGH/MEDIUM/LOW correctly assigned) · path-encapsulation-no-cross-engine-reach.test.mjs (PATH-05 from innovation #26) · invoke-language-not-read-execute.test.mjs (REF-03 from innovation #26) · step-file-naming-format.test.mjs (STEP-08 BMM-derived — `step-NN-kebab-description.md` exact format) · step-file-no-forward-load.test.mjs (STEP-09 BMM-derived — step file MUST NOT reference content of step N+1 or later, regex-checkable) · step-file-resumable-tracks-completion.test.mjs (STEP-10 BMM-derived — workflow declaring resumable: true must have stepsCompleted handler that appends entries on each step completion) · caveman-compress-roundtrip.test.mjs · caveman-glossary-complete.test.mjs · caveman-passthrough-on-missing-glossary.test.mjs (R9 lossless guarantee) · round-trip-validation-detects-gaps.test.mjs (innovation #27 — fixture with deliberately-removed info from compressed, validation detects it) · round-trip-validation-detects-hallucinations.test.mjs (innovation #27 — fixture with added info in reconstruction, validation detects it) · round-trip-fix-pass-limit-2.test.mjs (innovation #27 — third fix pass attempt errors out) · round-trip-skipped-on-routine-logs.test.mjs (innovation #27 — when-to-use policy enforced) · subagent-token-budget.test.mjs · subagent-readonly.test.mjs · subagent-doctrine-no-llm-roleplay.test.mjs (innovation #21 — diversity-of-thought rule enforced; CI fails if a single LLM call is asked to roleplay 2+ reviewer perspectives) · adversarial-reviewer-min-10-issues.test.mjs (innovation #21 BMAD-derived; subagent re-analyzes deeper if <10 found) · adversarial-reviewer-finds-whats-missing.test.mjs (innovation #21 BMAD-derived; flags absent items, not just present-and-wrong) · edge-case-hunter-json-schema.test.mjs (innovation #21 BMAD-derived; output validates against {location, trigger_condition, guard_snippet, potential_consequence}) · edge-case-hunter-orthogonal-to-adversarial.test.mjs (innovation #21 — both subagents on same fixture produce non-overlapping findings) · editorial-prose-three-column-output.test.mjs (innovation #21 BMAD-derived; Original / Revised / Changes structure) · editorial-prose-preserves-voice.test.mjs (innovation #21; communication-fixes only, not style-opinion changes) · editorial-structure-recommendations.test.mjs (innovation #21; CUT/MERGE/MOVE/CONDENSE/QUESTION/PRESERVE all reachable) · editorial-structure-reduction-estimate.test.mjs (innovation #21; word-count delta calculated) · graph-blast-radius-recall.test.mjs · graph-decide-use-skip-on-trivial.test.mjs (R13) · verify-work-question-extraction.test.mjs · verify-work-skip-on-non-feature.test.mjs (R16) · verify-work-concern-ordered-not-file-ordered.test.mjs (innovation #23 BMAD-derived — walkthrough groups by concern) · verify-work-detail-pass-blast-radius-tagged.test.mjs (innovation #23 — tags include auth/schema/security) · verify-work-conversational-branching.test.mjs (innovation #23 — user can ask 'run advanced elicitation on the error handling') · verify-work-5-button-menu.test.mjs (innovation #23 BMM-derived — Approve/Edit/Skip/Rework/Discuss all reachable, Skip records verified-deferred + queues blocking proposal) · seed-trigger-evaluator.test.mjs · plugin-fallback-graceful.test.mjs (R17 — simulate caveman/cgr/cck missing for each, assert native lite kicks in, no crash) · plugin-version-pin-enforced.test.mjs · progressive-disclosure-l1-l2-l3.test.mjs (innovation #7 BMAD-derived — L1 ≤100 tk, L2 < 5k tk, L3 unlimited & on-demand) · shard-doc-roundtrip.test.mjs (BMAD Layer 2 — split + reconcatenate produces original) · shard-doc-handle-original.test.mjs (BMAD Layer 2 — delete/archive/keep options work) · index-folder-descriptions-3-10-words.test.mjs (BMAD Layer 2 — description quality enforced) · no-bmad-layer1-shape.test.mjs (R11 — grep all SKILLs/contracts/CLI for forbidden Layer-1 patterns: persona names Mary/John/Winston/Amelia/Sally/Paige, agent menu codes CP/DS/CA/QD/etc., 'party mode', 'nexus next', 'NBB', 'Engine Builder', 'BMad Builder', 'module marketplace') · tier-policy-respected.test.mjs (R2 — Tier-1 only on default install, exactly 8 innovations enabled) · core-token-budget-480.test.mjs (R4) · executive-summary-fits-one-page.test.mjs (R1) · changelog-pattern-provenance-section-present.test.mjs (innovation #25/#26/#27 BMAD attribution lives ONLY in CHANGELOG, not in user-facing names)"
    status: pending
  - id: validate
    content: "Final validation: read every SKILL.md, token audit, contract chain has no orphans, every engine declares full _genome.yaml + _capability.yaml + customize.yaml (innovation #25), every engine has failure-modes.md + anti-patterns.md + at least one template, all 27 innovations present in CONVENTIONS.md with tier mapping, META layer wraps every domain engine, _style-reference/ referenced from every consumer engine, HERMES edit-boundary enforcement test passes, HERMES baseline-improvements loaded with ≥30 seeded patterns (R7), HERMES elicitation-method library applied (innovation #15), HERMES OLD/NEW/Rationale display rendered for every proposal (innovation #15.4-bis BMM-derived), HERMES 5-button Approve/Edit/Skip/Reject/Discuss menu reachable (innovation #15.4-bis BMM-derived), HERMES scope-tag (minor/moderate/major) and blocking flag set per proposal (innovation #15 BMM-derived), HERMES blocking proposals re-surface every SessionStart until resolved — Skipped does NOT clear (innovation #15 BMM-derived), HERMES effectiveness-tracker.yaml reconciles applied proposals against next 5 sessions and computes verdict (innovation #15.9 BMM-derived), HERMES auto-queues confidence-tier promotion on score ≥0.8 + window complete and revert proposal on ≤0.3 (innovation #15.9 BMM-derived), Project Memory conflict-detection + 3-way merge tests pass (R15), Project Memory critical-implementation-rules section auto-loaded by every engine (innovation #18), Engine Modularity graceful-degradation + 4-layer merge tests pass (innovation #17), Engine Customization Layer overrides merge correctly across scalar/array/keyed-array (innovation #25), Engine Customization Layer locked fields rejected if overridden (innovation #25), Engine Customization Layer persistent-facts loaded with `file:` prefix resolution + 2k token cap per entry (innovation #25 BMM-derived), Engine Customization Layer activation-steps-prepend/append + on-complete hooks fire in correct order with on-complete skipped on engine error (innovation #25 BMM-derived), all 6 lifecycle hooks fire in order, caveman-glossary covers every short-form + passthrough on missing (R9 lossless guarantee), round-trip validation detects gaps + hallucinations on fixtures (innovation #27), round-trip fix-pass limit 2 enforced (innovation #27), every subagent has owner-engine + token budget ≤1500 (R12), all 4 BMAD-derived review subagents present + behave (innovation #21: adversarial-reviewer min-10-issues, edge-case-hunter JSON-schema-valid, editorial-prose 3-column, editorial-structure recommendation set), subagent-doctrine-no-llm-roleplay test passes (diversity-of-thought enforcement), graph blast-radius achieves 100% recall + decide-use-skip works on trivial changes (R13), verify-work extracts ≥1 question per acceptance criterion + organizes walkthrough by CONCERN not file + tags detail-pass with auth/schema/security risk markers + supports conversational branching (innovation #23 BMAD-derived) + 5-button menu reachable with Skip recording verified-deferred and auto-queueing blocking proposal (innovation #23 BMM-derived), seed triggers evaluate without crashing, plugin-fallback-graceful test passes for all 3 Bucket-A plugins missing scenarios (R17), validator-30-rules test passes — every rule fires on violation + passes on clean fixture (innovation #26 expanded with STEP-08/09/10 BMM-derived), validator-Pass1 runs in <2s with no LLM calls including the 2 new deterministic step-file rules (innovation #26), PATH-05 encapsulation enforced — no cross-engine internal-file references (innovation #26), REF-03 invocation language uses 'invoke' not 'read'/'follow' (innovation #26), STEP-08 step-file naming format enforced (innovation #26 BMM-derived), STEP-09 no forward-loading enforced — step file cannot reference content of step N+1 or later (innovation #26 BMM-derived), STEP-10 stepsCompleted tracking enforced for resumable workflows (innovation #26 BMM-derived), progressive-disclosure L1 ≤100 tk + L2 <5k tk enforced (innovation #7 BMAD-derived), shard-doc roundtrip preserves content (BMAD Layer 2), index-folder produces 3-10 word descriptions (BMAD Layer 2), no-bmad-layer1-shape test passes — no persona names / agent codes / Party Mode / nexus-next / NBB / Engine Builder / BMad Builder / module marketplace anywhere in plan or files (R11), CHANGELOG.md 'Pattern provenance' section attributes BMAD Layer 2 patterns (#25/#26/#27 + 4 reviewers + checkpoint-preview + elicitation + L1/L2/L3 + shard + index) but no BMAD branding leaks into engine names/contracts/CLI, tier-policy.yaml respected so --core-only enables exactly 8 innovations (R2), 00_CORE pro-mode SKILL.md ≤480 tokens (R4), 0P_PLUGINS adds zero tokens when no plugins installed, EXECUTIVE_SUMMARY.md ≤1 page (R1), README positioning sentence appears in first 3 sentences (R5)"
    status: pending
isProject: false
---

# NEXUS APEX v4.0 — Elite Web Architecture

## Goal

Sibling folder `NEXUS_v4_APEX/` next to `NEXUS_v3_FINAL/`. Web-focused (Next.js 15 App Router as default). 22 core engines + 4 operator engines carried over from v3. Token-efficient via tier-loaded resources, glyph compression, and adaptive modes. First-in-history: every engine emits a typed contract artifact.

## External Repo Strategy — Three Buckets (Plugin / Pattern / Conflict-Avoid)

Seven reference repos were analyzed. They do NOT all relate to NEXUS the same way. After deep analysis of BMAD's actual codebase (not just its README), it became clear BMAD itself **splits into two layers**: a top-layer orchestrator that conflicts with NEXUS, and a bottom-layer infrastructure of validators/reviewers/customization patterns that strengthen NEXUS without conflict. So BMAD ends up partly in Bucket B and partly in Bucket C.

```mermaid
graph TB
    Repos[7 Reference Repos]
    Repos --> A[Bucket A: Plugin Wrappers]
    Repos --> B[Bucket B: Pattern Absorptions]
    Repos --> C[Bucket C: Conflict-Avoid]

    A --> A1[caveman npm package]
    A --> A2[code-review-graph pip MCP]
    A --> A3[claude-capsule-kit npm hooks]

    B --> B1[hermes-agent self-improvement pattern]
    B --> B2[pretext typography measurement principle]
    B --> B3[get-shit-done 5-stage flow + UAT]
    B --> B4[bmad-method Layer 2: validators + reviewers + overrides + checkpoint + elicitation + shard + index]

    C --> C1[bmad-method Layer 1: 12 personas + 4-phase + 34 workflows + module marketplace]
```

### Bucket A: Plugin Wrappers (NEXUS soft-depends, orchestrates via contracts, native fallback if missing)

These are **real installable packages** with proven benchmarks. NEXUS treats them as plugins, not as inspiration. Better to wrap and orchestrate than to reinvent.

| Plugin | Install command | Wrapped by | Native fallback if absent |
| --- | --- | --- | --- |
| `caveman-shrink` (and `caveman-compress`) | `npm i -D caveman-shrink` | `90_MEMORY/lib/caveman-adapter.mjs` | NEXUS-native lite compressor (glossary-only, no `.original` backup) |
| `code-review-graph` | `pip install code-review-graph` (Python MCP daemon) | `00_CORE/graph/cgr-adapter.mjs` | NEXUS-native lite graph (basic file-import tracking, no AST or blast-radius math) |
| `claude-capsule-kit` (CCK) | `npm i -g claude-capsule-kit` | `0A_ANTISLOP/hooks/cck-adapter.mjs` | NEXUS-native lite hooks (3 of the 6 lifecycle hooks; no SQLite session memory) |

**The new META utility `0P_PLUGINS/`** owns plugin install/uninstall/health/version-pin/contract-adapt and is the single integration point. Adapters translate plugin-native JSON to NEXUS contract schema. If `0P_PLUGINS` reports a plugin as missing or unhealthy, NEXUS automatically falls back to the lite native implementation and logs a `[plugin-fallback]` entry to `90_MEMORY`. Soft-dependency means: works fully without plugins, works better with them. **No hard breakage from plugin absence.**

```yaml
# nexus.installed.yaml — plugin section (new)
plugins:
  caveman-shrink:
    version-pin: ^2.x
    health-check: caveman --version
    contract-adapter: 90_MEMORY/lib/caveman-adapter.mjs
    fallback: native-lite
  code-review-graph:
    version-pin: ^0.5.x
    health-check: cgr health
    contract-adapter: 00_CORE/graph/cgr-adapter.mjs
    fallback: native-lite
  claude-capsule-kit:
    version-pin: ^1.x
    health-check: cck doctor
    contract-adapter: 0A_ANTISLOP/hooks/cck-adapter.mjs
    fallback: native-lite
```

### Bucket B: Pattern Absorptions (NEXUS implements natively — no install)

These repos are not pluggable into NEXUS as-is. We adopt the *concept* and re-implement, because:
- `hermes-agent` is a standalone agent, not a library — only the self-improvement *protocol* transfers
- `pretext` is a niche pure-JS measurement library — only the *principle* (browser-as-ground-truth) is doctrine for `04_TYPE`
- `get-shit-done` is a competing framework — we adopt 5-stage flow + verify-work UAT + seeds-and-threads but do not install GSD

### Bucket C: Conflict-Avoid (NEXUS does NOT adopt — orchestrator-slot only)

**`bmad-method` Layer 1 (the orchestrator)** is a complete competing meta-tool with 12 named personas (Mary the Analyst, John the PM, Winston the Architect, Amelia the Dev, Sally the UX, Paige the Tech Writer), a 4-phase agile methodology (Analysis → Planning → Solutioning → Implementation), 34+ guided workflows, Party Mode multi-agent debates, BMad Builder meta-tool, agent menu trigger codes (`CP`, `DS`, `CA`, etc.), and a module marketplace. This layer occupies the **same architectural slot as NEXUS itself** — both want to be the orchestrator that drives sessions. Trying to install both creates a framework-conflict.

**Decision: NEXUS does NOT adopt BMAD's Layer-1 orchestrator patterns. BMAD has a strong community and will keep evolving on its own trajectory. Users who prefer BMAD's persona-driven SDLC should use BMAD directly. NEXUS stays a contract-first web meta-tool with a different philosophy.**

Specifically declined from BMAD Layer 1 (still NOT adopted):
- 12-26 named personas (Mary, John, Winston, Amelia, Sally, Paige) — cosmetic; NEXUS engines have IDs not characters
- 4-phase canonical methodology — NEXUS uses GSD-derived 5-stage flow (discuss/plan/execute/verify/ship)
- 34+ guided workflows on top of agents — NEXUS's 22 domain engines + their contract chain ARE the workflow
- Party Mode multi-agent debates — NEXUS uses sequential routing through `00_CORE`; trade-off decisions surface as Decision-Trace artifacts
- `bmad-help` "what's next?" command — NEXUS solves R10 (discoverability) via routing matrix + maturity heat-map + ENGINE_CHEATSHEET.md
- BMad Builder (BMB) meta-tool for project-local engines — out of scope for v4
- Agent menu trigger codes — NEXUS uses contract-driven routing
- Module marketplace + npm publishing — out of scope
- Test Architect (TEA) as separate module — `18_TEST` covers risk-based test strategy
- Game Dev / Creative Intelligence Suite modules — out of scope (web focus)

### Bucket B-prime: BMAD Layer 2 absorbed (infrastructure patterns, no orchestrator-conflict)

After analyzing BMAD's actual codebase, the layer beneath the persona-orchestrator turned out to be substantial **infrastructure** that strengthens NEXUS. These patterns are surgical, NOT competing for the orchestrator slot, and adopted as Bucket-B pattern-absorption:

| BMAD Layer-2 source | NEXUS adoption |
| --- | --- |
| `tools/skill-validator.md` (27-rule catalog) + `validate-skills.js` (14 deterministic) | Innovation **#26 Two-Pass Contract Validator** — full 27-rule catalog adapted to NEXUS contracts, with deterministic + inference-based two-pass model. CRITICAL/HIGH/MEDIUM/LOW severity. PATH-05 encapsulation rule (no engine reaches into another engine's files). |
| `bmad-distillator` Stage 4 round-trip validation | Innovation **#27 Lossless Compression Proof** — optional `--validate` flag on caveman compression spawns reconstructor subagent, semantic-diffs against original, reports gaps + hallucinations. |
| `bmad-customize` 4-layer TOML override system | Innovation **#25 Engine Customization Layer** — per-engine `nexus.custom/<engine>.yaml` and `<engine>.user.yaml` with sparse overrides (only changed fields), 4-layer merge: install-base → user-base → team-override → user-override. Scalars override, arrays append, keyed-arrays-of-tables replace by key. |
| `bmad-checkpoint-preview` 5-step concern-ordered review | Strengthens innovation **#23 Verify-Work UAT** — replaces "extract questions from acceptance criteria" with Orientation → Walkthrough (organized by CONCERN) → Detail Pass (2-5 highest-blast-radius spots tagged `[auth]`/`[schema]`/`[security]`) → Testing (manual observations) → Wrap-Up. |
| `bmad-review-adversarial-general` (10-issue minimum, finds-what's-missing) | Strengthens innovation **#21 Specialist Subagents** — adds `adversarial-reviewer` subagent owned by `0A_ANTISLOP`. |
| `bmad-review-edge-case-hunter` (mechanical path-tracing, JSON output) | Strengthens innovation **#21** — adds `edge-case-hunter` subagent (orthogonal to adversarial — both run in parallel for full coverage). |
| `bmad-editorial-review-prose` (Microsoft Style Guide, 3-column fix table) | Strengthens innovation **#21** — adds `editorial-prose-reviewer` subagent. |
| `bmad-editorial-review-structure` (CUT/MERGE/MOVE/CONDENSE/QUESTION/PRESERVE) | Strengthens innovation **#21** — adds `editorial-structure-reviewer` subagent. |
| `bmad-party-mode` insight: "single-LLM roleplay converges, real subagents disagree" | Strengthens innovation **#21** — explicit doctrine note: ALWAYS spawn parallel real subagents for adversarial / edge-case / structural review; never roleplay multiple perspectives in one LLM. |
| `bmad-advanced-elicitation` (5 elicitation methods, iterative refinement) | Strengthens innovation **#15 HERMES** — adds elicitation-method library that HERMES uses to deepen proposals before surfacing. |
| `bmad-shard-doc` (split markdown by `##` headers + index) | New utility script `scripts/shard.mjs` (Tier-3, opt-in). |
| `bmad-index-docs` (auto folder index from file purposes) | New utility script `scripts/index.mjs` (Tier-3, opt-in). |
| Agent Skills open-standard 3-tier progressive disclosure (L1 metadata / L2 instructions / L3 resources) | Strengthens innovation **#7 Adaptive Modes** — formal naming aligned with agentskills.io spec. Maps to existing lite/pro/apex. |
| `project-context.md` "Critical Implementation Rules — focus on UNOBVIOUS" | Strengthens innovation **#18 Project Memory** — adds `critical-implementation-rules:` section to `nexus.project.yaml`, auto-loaded by every engine. |
| 4-layer TOML config merge semantics | Strengthens innovation **#17 Engine Modularity** — explicit 4-layer merge for `nexus.installed.yaml`, aligns with #25 override layer. |
| `persistent_facts` field + `activation_steps_prepend`/`_append`/`on_complete` hooks (BMM workflows) | Strengthens innovation **#25 Engine Customization Layer** — `customize.yaml` schema gains `persistent-facts:` (file-prefixed entries auto-load) and 3 lifecycle hook arrays per engine. Engines become customizable not just by data overrides but by workflow shape. |
| `bmad-correct-course` OLD/NEW/Rationale + `Approve [a]`/`Edit [e]`/`Skip [s]` menu + Incremental/Batch mode | Strengthens innovation **#15 HERMES** — every proposal renders OLD/NEW/Rationale; user gets 3-button menu (not binary y/n); Incremental mode reviews one-at-a-time, Batch reviews bundled set. Replaces previous y/n/modify in step 7. |
| `bmad-correct-course` change-scope classification (Minor/Moderate/Major) + Critical-Path tier | Strengthens innovation **#15 HERMES** — every proposal carries `scope:` tag and optional `blocking: true` flag. Blocking proposals re-surface every session-start until resolved. Routes triage decisions in `00_CORE`. |
| `bmad-retrospective` previous-retro follow-through reconciliation | Strengthens innovation **#15 HERMES** — adds **proposal effectiveness tracking** (sub-section 15.9): every applied proposal gets reconciled against subsequent sessions; tagged Completed/InProgress/NotAddressed; closes the learning loop ("did this change actually help?"). New artifact `0H_HERMES/contracts/effectiveness-tracker.yaml`. |
| BMM workflow step-file architecture (`step-NN-description.md` + just-in-time loading + `stepsCompleted` frontmatter) | Strengthens innovation **#26 Two-Pass Contract Validator** — adds STEP-archive rules to the catalog: STEP-08 step-file naming format, STEP-09 just-in-time loading (no forward-loading of later steps), STEP-10 `stepsCompleted` frontmatter array required for resumable workflows. Catalog grows from 27 to 30 rules. |

Total innovations: **27** (3 new — all infrastructure-level, none orchestrator-shaped). 7 additional Layer-2 patterns from BMM-skills round-2 audit fold into existing innovations (no new count). Total engines: **25 core + 4 operator** = 29 SKILLs. Plus META utility `0P_PLUGINS/` (~150 token cost active, zero when no plugins installed). Plus 4 new specialist subagents under `0A_ANTISLOP`. Plus `nexus.custom/` directory for per-engine overrides. STEP catalog expanded from 27 → 30 rules. New artifact `0H_HERMES/contracts/effectiveness-tracker.yaml` for HERMES proposal-effectiveness reconciliation.

BMAD attribution lives in `CHANGELOG.md` under "Pattern provenance." Innovation names are NEXUS-native: #25 Engine Customization Layer, #26 Two-Pass Contract Validator, #27 Lossless Compression Proof.

---

## External Repo Synthesis — Pros Adopted (Buckets A + B detail)

Below is the consolidated "pros pull-list" for the 7 repos NEXUS relates to. Bucket-A plugins are wrapped via `0P_PLUGINS` adapters with native fallback. Bucket-B repos contribute patterns NEXUS implements natively. BMAD appears twice — Layer 2 patterns under Bucket B, Layer 1 explicitly excluded under Bucket C.

### 1. claude-capsule-kit (CCK) — `arpitnath/claude-capsule-kit` [Bucket A: wraps `claude-capsule-kit` npm; lite fallback if absent]
Engineering toolkit: SQLite session memory + 6 lifecycle hooks + 18 specialist subagents + crew teams via git worktrees.

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| SQLite memory store (`capsule.db`) with namespaces/types/tags | `90_MEMORY` adds `.nexus/memory.db` alongside human-readable `nexus.project.yaml` | YAML is for humans + git diff; SQLite is for fast structured queries |
| 6 lifecycle hooks (`SessionStart`/`PostToolUse`/`PreToolUse`/`PreCompact`/`SessionEnd`/`Stop`) | Innovation #20 — owned by `0A_ANTISLOP/hooks/` | Each hook fires `nexus-gate` checks |
| Auto-restore previous context on session start | `00_CORE` phase 1 already reads memory; CCK validates the pattern | — |
| Continuity doc saved before context compacts (`PreCompact`) | `90_MEMORY` writes `session-handoff.md` (caveman-compressed) | Solves "context window fills up mid-task" |
| 18 fresh-context specialist agents (read-only investigators) | Innovation #21 — `_subagents/` per engine | error-detective, code-reviewer, refactoring-specialist, security-engineer, etc. all gain a NEXUS home |
| Crew teams via git worktrees + roles + merge preview + activity monitor | Strengthens innovation #14 (per-agent isolation) | Roles: developer/reviewer/tester/architect — adopt as-is |
| Discovery sharing in shared namespace | `90_MEMORY` adds `discoveries:` section to `nexus.project.yaml` | — |
| Worktree GC + health monitoring (detect crashed/hung agents) | Adds `nexus crew gc` + `nexus crew doctor` to scripts/ | — |
| Dependency tools: `query-deps`, `impact-analysis`, `find-circular`, `find-dead-code` | Powers innovation #22 (Tree-sitter Code Graph) | — |
| Progressive-reader for files > 50KB (75-97% token savings) | `00_CORE` adopts as a default tactic when reading large user files | — |

### 2. caveman — `JuliusBrussee/caveman` [Bucket A: wraps `caveman-shrink` + `caveman-compress` npm; lite fallback if absent]
Token compression: ~75% output tokens, ~46% input tokens, 100% technical accuracy, with proven benchmarks across 10 tasks (range 22-87% savings).

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| Caveman intensity levels: `lite` / `full` / `ultra` | Strengthens innovation #7 (Adaptive Modes) — keeps existing `lite/pro/apex` and adds `--caveman` flag for output style | Output tone modes are independent of routing modes |
| `caveman-compress` for memory files (~46% reduction, keeps `.original.md` backup) | Innovation #19 — applied to `nexus.project.yaml` decisions log + `session-handoff.md` | **Directly answers user's "Logs of the Memory project should store in Short" request** |
| `caveman-shrink` MCP middleware (compresses tool descriptions) | Adds `nexus shrink` for engine resource bundling at install time | Engine `description:` strings get compressed when loaded |
| `caveman-stats` (real session token usage + savings + USD) | Adds `nexus stats` to scripts/ | Reads `.nexus/audit.log` |
| `caveman-commit` (Conventional Commits ≤50 char subject, why-over-what) | Innovation #14 ANTI-SLOP gate adds `nexus commit-check` | Pre-commit hook |
| `caveman-review` (one-line PR comments: `L42: bug: user null. Add guard.`) | Adopted by `code-reviewer` subagent in `08_A11Y` + `15_SECURE` + `17_GOVERN` | — |
| Cavecrew subagents emit ~60% fewer tokens than vanilla | Sets the token-budget target for the 18 specialist subagents (innovation #21) | Hard ceiling: 1500 tokens/subagent output |
| 3-arm eval harness (terse vs skill — proper control) | Adopted into `tests/token-budgets-respected.test.mjs` | — |

**Caveman-compressed decision log example** (innovation #19):
```yaml
- id: 2026-04-10-002
  by: PALETTE
  chose: OKLCH
  why: "perceptual uniformity → accessible scales"
  src: [M02.1, oklch.com]
  conf: D
  alts: [HSL: non-uniform-L, LAB: clip, LCH: legacy]
```
vs. ~50% larger long-form. Each entry stays ≤120 tokens; `.original.yaml` backup preserved.

### 3. code-review-graph — `tirth8205/code-review-graph` [Bucket A: wraps `code-review-graph` Python MCP; lite fallback if absent]
Tree-sitter-powered local knowledge graph with blast-radius analysis; **8.2× average token reduction** across 6 real repos (range 6.9-16.4×); 100% recall on impact analysis.

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| Tree-sitter AST → graph of nodes (functions/classes/imports) + edges (calls/inheritance/test coverage) | Innovation #22 — new `0G_GRAPH` lightweight META utility (NOT a full engine, just a service inside `00_CORE`) | Builds nexus-internal contract graph + user codebase graph |
| Blast-radius analysis: change → callers + dependents + tests affected | `00_CORE` planning phase uses this when re-running on existing project | "If user changes `tokens-color.json`, what engines/components/contracts are affected?" |
| Incremental updates < 2s via SHA-256 diff | `00_CORE` graph layer is incremental | Avoids re-parsing the whole project on every session start |
| `get_minimal_context_tool` (~100 tokens — call this first) | `00_CORE` Phase 1 default: load minimal context from graph before deciding what else to read | — |
| Edge confidence scoring (3-tier: EXTRACTED / INFERRED / AMBIGUOUS) | Aligns with existing innovation #3 (Confidence Tiering) — adopt same vocabulary | — |
| Hub & bridge detection (most-connected nodes, betweenness centrality) | `00_CORE` maturity heat-map enriched: surfaces which engines/files are project chokepoints | — |
| Surprise scoring (cross-community/cross-language/peripheral-to-hub coupling) | `0A_ANTISLOP` gate: warn on architectural surprises | — |
| `.code-review-graphignore` ignore patterns | NEXUS adopts `.nexus-graph-ignore` | — |
| Tool filtering for token-constrained envs (`--tools` flag) | `00_CORE` `lite` mode hides 3/4 of MCP tools | — |
| 5 MCP prompt templates: review_changes, architecture_map, debug_issue, onboard_developer, pre_merge_check | Adopted as `00_CORE/templates/prompts/*.md` | — |

### 4. get-shit-done (GSD) — `gsd-build/get-shit-done` [Bucket B: pattern-absorbed — NOT installed]
Spec-driven 5-stage flow with wave execution + minimal install + verify-work UAT + workstreams.

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| 5-stage flow: `new-project` → `discuss-phase` → `plan-phase` → `execute-phase` → `verify-work` → `ship` → `complete-milestone` | Refines `01_FORGE` + `00_CORE` orchestration | Adds explicit `discuss-phase` step with `CONTEXT.md` output BEFORE planning |
| `CONTEXT.md` per phase (gray-area resolution captured before research/planning) | New artifact emitted by `01_FORGE` per phase | Feeds researcher AND planner |
| Wave execution: parallel within wave, sequential between waves | `00_CORE` orchestration phase 8 — explicit | "Vertical slices > horizontal layers for parallelization" |
| `--minimal` install profile (94% cold-start reduction; 86 skills → 6, 33 subagents → 0) | Refines innovation #17 (Engine Modularity) — adds `--profile minimal/standard/full` to `nexus install` | Solves token-floor problem for local LLMs |
| Skill consolidation: 86 → 59 (4 grouped skills absorb 31 micro-skills) | Confirms our 25-engine ceiling was right; do NOT proliferate | "wrap-up", "fix", "next" become flags on parent commands |
| Atomic git commits per task (git bisect-friendly) | `0A_ANTISLOP` gate enforces | — |
| XML prompt formatting for tasks (`<task>`, `<files>`, `<action>`, `<verify>`, `<done>`) | Adopted as `00_CORE/templates/task.xml.template` | — |
| `verify-work` UAT step ("This is where you confirm it actually works") | Innovation #23 — new step in `00_CORE` orchestration after execution | Extracts testable deliverables, walks user through one-by-one, auto-spawns debug agents on failure |
| Multi-agent orchestration: thin orchestrator + specialist subagents (orchestrator never does heavy lifting) | Confirms our META layer architecture | — |
| Plans run in fresh 200K context (zero accumulated garbage) | Confirms our subagent isolation | — |
| Workstreams (parallel milestone work) + Multi-Project Workspaces | `90_MEMORY` adds `workstream:` field; supports `nexus.project.yaml` per workstream | — |
| Spike & Sketch (throwaway experiments outside main flow) | `01_FORGE` adds `spike/` + `sketch/` dirs in artifacts | — |
| Brownfield: `/gsd-map-codebase` before `new-project` | Innovation #22 (Tree-sitter graph) IS the brownfield map | First-time-on-existing-codebase flow |
| Backlog & Threads: `plant-seed` (forward-looking with trigger conditions), `add-todo`, `thread` (cross-session), `note` | Innovation #24 — owned by `90_MEMORY` | Solves "ideas that surface at the right milestone" |
| Schema drift detection (flags ORM changes missing migrations) | `15_SECURE` + `11_DATA` gates | — |
| Security enforcement anchored to threat models | `15_SECURE` deepens — already in plan | — |
| Scope reduction detection (prevents planner silently dropping requirements) | `0A_ANTISLOP` gate: diff `REQUIREMENTS.md` against `PLAN.md`, fail if requirements lost | — |
| Path traversal prevention + prompt injection scanner (PreToolUse guard hook) | `0A_ANTISLOP` adopts `security.cjs`-equivalent module | — |
| 3 model profiles (quality/balanced/budget/inherit) | Adopts as `nexus.project.yaml.config.profile` | — |
| Per-runtime review-model selection (`review.models.<cli>`) | Same | — |
| `forensics` post-mortem investigation of failed runs | New `nexus forensics` script | Diagnoses stuck loops, missing artifacts, git anomalies |
| `pause-work` / `resume-work` (HANDOFF.json) | `90_MEMORY` adds `handoff.json` artifact | Caveman-compressed |

### 5. hermes-agent — `NousResearch/hermes-agent` [Bucket B: pattern-absorbed — NOT installed]
Self-improving learning agent: skills from experience, periodic memory nudges, FTS5 session search, Honcho dialectic user modeling, cron scheduling.

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| Built-in learning loop: agent creates skills from experience, improves them DURING use | Validates innovation #15 HERMES; adds "improve during use" mode (not just post-session) | — |
| Honcho dialectic user modeling (deepening model of user across sessions) | `90_MEMORY` adds `user-model.yaml` (preferences, working style, vocabulary) | — |
| Agent-curated memory with periodic nudges (auto-suggest "save this insight?") | `0H_HERMES` adds `nudge.mjs` — fires after N decisions accumulated | Nudge is a PROPOSAL (still requires user approval per innovation #15) |
| Autonomous skill creation after complex tasks | `0H_HERMES` post-session loop: "you did X 3 times — promote to skill?" | User approves per existing HERMES protocol |
| FTS5 session search with LLM summarization for cross-session recall | `90_MEMORY/.nexus/memory.db` includes FTS5 index over decisions, gates, sessions | — |
| Compatible with [agentskills.io](https://agentskills.io) open standard | NEXUS engines export `agent-skills.json` manifest | Cross-tool portability |
| Trajectory compressor for training | Concept reused for HERMES audit log compression | — |
| Cron scheduler with platform delivery (daily reports, nightly backups, weekly audits) | Optional integration via `91_PORTFOLIO`/operator layer | "weekly nexus health audit" |
| Spawn isolated subagents for parallel workstreams | Already covered by CCK crew teams | — |
| `/compress`, `/usage`, `/insights` commands | Maps to `nexus stats`, `nexus compress` (caveman), `nexus insights` (HERMES proposals waiting) | — |
| `/personality` system | Optional `nexus.project.yaml.persona` (already planned) | — |
| `/retry`, `/undo` last turn | `90_MEMORY` audit log enables both | — |
| Multi-runtime support (works in CLI, Telegram, Discord, etc.) | NOT adopted — out of scope for v4 (web dev focus) | — |

### 6. pretext — `chenglou/pretext` [Bucket B: principle-absorbed — NOT installed]
Pure-JS text measurement WITHOUT DOM (no `getBoundingClientRect` reflow); browser font engine as ground truth.

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| **Browser-as-ground-truth** principle: cache real measurements, then run pure arithmetic in hot path | `04_TYPE` + `06_LAYOUT` gates: don't guess fluid type/spacing — measure in real browser, cache, validate | "AI-friendly iteration method" — directly applicable |
| Pre-compute once, cheap-replay (`prepare()` once + `layout()` many times) | `04_TYPE` template: pre-compute fluid scale at build time, hot path is arithmetic only | Saves runtime perf |
| Multilingual support (CJK / RTL / emoji / soft hyphens) baked in | `04_TYPE/resources/multilingual.md` adopts as authoritative reference | — |
| Soft-hyphen-aware line breaking | `04_TYPE` advisory rule | — |
| `system-ui` is unsafe for measurement on macOS — use named font | `04_TYPE` hard-block: ban `system-ui` in production fluid scale calculations | Maps to ANTI-SLOP gate |
| Variable-font axes only count when reflected in `font` shorthand | `04_TYPE/resources/font-loading.md` advisory | — |
| Whitespace normalization & boundary collapse logic | `04_TYPE` references | — |

**Pretext is narrowest in scope** — only relevant to the typography/measurement engine. Adopted as a *resource reference* rather than a structural pattern.

### 7. bmad-method — `bmad-code-org/BMAD-METHOD` [Bucket B Layer 2 + Bucket C Layer 1]

**Why BMAD splits across two buckets:**

After analyzing BMAD's actual codebase (not just its README), it became clear BMAD has two architectural layers. The README sells Layer 1 (the persona-orchestrator). The codebase reveals Layer 2 (a substantial validator/reviewer/customization infrastructure underneath). Layer 1 conflicts with NEXUS; Layer 2 strengthens it.

#### 7A — Layer 2 patterns ABSORBED (Bucket B-prime)

| Pattern adopted | Where it lands in v4 | Notes |
| --- | --- | --- |
| **27-rule skill validator catalog** (`tools/skill-validator.md` + `tools/validate-skills.js`): 14 deterministic rules + 13 inference-based, severity tiering CRITICAL/HIGH/MEDIUM/LOW, JSON output | Innovation **#26 Two-Pass Contract Validator** — owned by `00_CORE` + `scripts/validate-contracts.mjs` + `00_CORE/resources/validator-rules.md` | Adapts SKILL-01..07, WF-01..03, PATH-01..05, STEP-01..07, SEQ-01..02, REF-01..03 to NEXUS contracts. PATH-05 enforces engine encapsulation. |
| **Round-trip lossless compression validation** (`bmad-distillator` Stage 4): spawn reconstructor with ONLY compressed artifact, semantic-diff against original, report gaps + hallucinations | Innovation **#27 Lossless Compression Proof** — owned by `90_MEMORY/scripts/round-trip-validate.mjs` + `0H_HERMES/_subagents/reconstructor.md` | Optional `--validate` flag on `nexus compress`. Limit 2 fix passes. Produces `validation-report.md` (PASS/PASS_WITH_WARNINGS/FAIL). |
| **Per-skill TOML override system** (`bmad-customize`): sparse overrides, 4-layer merge (install-base → user-base → team-override → user-override), scalar-override + array-append + keyed-array-replace-by-key | Innovation **#25 Engine Customization Layer** — `nexus.custom/<engine>.yaml` (team, committed) + `nexus.custom/<engine>.user.yaml` (user, gitignored) + `00_CORE/lib/resolve-customization.mjs` + `customize.yaml` declaration in each engine root | "Customize without forking." Engines declare which fields are overridable. |
| **Checkpoint Preview 5-step concern-ordered review** (`bmad-checkpoint-preview`): Orientation → Walkthrough (by concern, not file) → Detail Pass (2-5 highest-blast-radius spots tagged `[auth]`/`[schema]`/`[security]`) → Testing (manual observations) → Wrap-Up | Strengthens innovation **#23 Verify-Work UAT** — replaces extract-questions-from-AC with this 5-step interactive flow | Conversation-driven, not linear. User can branch out at any step. |
| **Adversarial review** (`bmad-review-adversarial-general`): cynical reviewer, finds-what's-missing, MIN-10 issues enforcement | Adds `adversarial-reviewer` subagent under `0A_ANTISLOP` | Token-capped at 1500 per #21 doctrine. |
| **Edge-case hunter** (`bmad-review-edge-case-hunter`): mechanical path-tracing, JSON output `{location, trigger_condition, guard_snippet, potential_consequence}`, orthogonal to adversarial | Adds `edge-case-hunter` subagent under `0A_ANTISLOP` | Both adversarial + edge-case ALWAYS run in parallel for orthogonal coverage. |
| **Editorial review — prose** (`bmad-editorial-review-prose`): Microsoft Writing Style Guide baseline, 3-column fix table (Original / Revised / Changes) | Adds `editorial-prose-reviewer` subagent under `0A_ANTISLOP` | Configurable via `reader_type: humans \| llm` parameter. |
| **Editorial review — structure** (`bmad-editorial-review-structure`): CUT/MERGE/MOVE/CONDENSE/QUESTION/PRESERVE recommendations + reduction estimate | Adds `editorial-structure-reviewer` subagent under `0A_ANTISLOP` | Useful for trimming oversized engine resources. |
| **Diversity-of-thought subagent doctrine** (insight from `bmad-party-mode`): "single-LLM roleplay converges; real subagents disagree" | Strengthens innovation **#21 Specialist Subagents** — explicit doctrine in `0A_ANTISLOP/resources/subagent-doctrine.md` | NEVER roleplay multiple reviewer perspectives in one LLM call; ALWAYS spawn parallel real subagents. |
| **Advanced elicitation method library** (`bmad-advanced-elicitation`): 5 iterative refinement techniques | Strengthens innovation **#15 HERMES** — `0H_HERMES/resources/elicitation-methods.md` + integrated into proposal-deepening loop | HERMES uses these to refine proposals before surfacing them, reducing low-value Tier-E noise. |
| **Markdown sharding** (`bmad-shard-doc`): split by `##` headers, generate folder + index, options to delete/archive/keep original | New utility script `scripts/shard.mjs` (Tier-3, opt-in) | For breaking up oversized engine resources. |
| **Folder auto-indexing** (`bmad-index-docs`): scan folder, read each file's purpose, generate concise descriptions grouped by type | New utility script `scripts/index.mjs` (Tier-3, opt-in) | Auto-maintained `index.md` for `_style-reference/` and per-engine `resources/`. |
| **Progressive disclosure 3-tier formal naming** (Agent Skills open standard, [agentskills.io](https://agentskills.io)): L1 metadata (~100 tokens, always loaded) / L2 instructions (`SKILL.md` body, <5k tokens, on-trigger) / L3 resources (unlimited, on-demand) | Strengthens innovation **#7 Adaptive Modes** — formal L1/L2/L3 naming alongside existing lite/pro/apex | Industry-standard alignment. Matches `cavecrew` and CCK conventions too. |
| **`project-context.md` "Critical Implementation Rules — UNOBVIOUS only"** philosophy | Strengthens innovation **#18 Project Memory** — new `critical-implementation-rules:` section in `nexus.project.yaml`, auto-loaded by every engine | "Document what agents will MISS, not what they'd infer from code." |
| **4-layer config merge semantics** | Strengthens innovation **#17 Engine Modularity** — explicit 4-layer merge for `nexus.installed.yaml` | install-base → user-base → team-override → user-override. Aligns with #25. |
| **PATH-05 encapsulation rule**: a skill must never reach into another skill's internal files; only public artifacts via `skill:name` invocation | Strengthens innovation **#1 Contract-First** — adds `path-encapsulation` rule to validator (#26) | An engine's `templates/`, `_subagents/`, `resources/` are private — others reach in only via `contracts/*` artifacts. |
| **REF-03 "invoke" language rule**: skill references must use the verb "invoke" (or "activate"/"launch"), not "read"/"follow"/"execute" | Strengthens innovation **#1 Contract-First** — adds `invoke-language` rule to validator (#26) | Distinguishes engine-as-unit (invoked) from file-as-document (read). |
| **STEP-04 halt-before-menu rule**: any step presenting a user menu must explicitly HALT and wait | Strengthens innovation **#15 HERMES** — every proposal that requires approval must explicitly HALT in the audit log (no silent advancement) | Maps to per-change approval requirement. |

#### 7B — Layer 1 patterns DECLINED (Bucket C — orchestrator-slot conflict)

These would compete with NEXUS for the orchestrator role and are explicitly NOT adopted:

| Layer-1 pattern | Status | Why declined |
| --- | --- | --- |
| 12-26 named personas (Mary, John, Winston, Amelia, Sally, Paige) | NOT adopted | Cosmetic. NEXUS engines have IDs, not characters. |
| 4-phase canonical methodology (Analysis → Planning → Solutioning → Implementation) | NOT adopted | NEXUS uses GSD-derived 5-stage flow already. |
| 34+ guided workflows on top of agents | NOT adopted | Our 22 domain engines + their contract chain ARE the workflow. |
| Party Mode multi-agent debates as core orchestration | NOT adopted | NEXUS uses sequential routing; trade-offs surface as Decision-Trace artifacts. (The diversity-of-thought INSIGHT is absorbed under #21, but not as a separate orchestration mode.) |
| `bmad-help` "what's next?" command | NOT adopted | R10 (discoverability) solved by routing matrix + maturity heat-map + ENGINE_CHEATSHEET.md. |
| BMad Builder (BMB) meta-tool for project-local engines | NOT adopted | Out of scope for v4. Users fork or contribute upstream. |
| Agent menu trigger codes (`CP`, `DS`, `CA`, etc.) | NOT adopted | NEXUS uses contract-driven routing. |
| Module marketplace + npm publishing | NOT adopted | Out of scope. |
| Test Architect (TEA) as separate module | NOT adopted | `18_TEST` covers risk-based test strategy. |
| Game Dev / Creative Intelligence Suite modules | NOT adopted | Out of scope (web focus). |

### Synthesis: Net additions to NEXUS APEX v4

- **8 new innovations** (#19-#27): caveman compression, lifecycle hooks, specialist subagents layer, code graph, verify-work UAT, backlog/seeds/threads, engine customization layer, two-pass contract validator, lossless compression proof. **Total: 27 innovations.**
- **No new top-level domain engines** — all patterns absorbed into existing 22-domain-engine architecture.
- **1 new META utility (`0P_PLUGINS/`)** — thin adapter layer for Bucket A plugins. ~150 tokens active, zero when no plugins installed.
- **4 new specialist subagents** under `0A_ANTISLOP`: `adversarial-reviewer`, `edge-case-hunter`, `editorial-prose-reviewer`, `editorial-structure-reviewer`. All token-capped at 1500 per #21.
- **1 new directory**: `nexus.custom/` for per-engine override files (#25).
- **3 new artifacts** in `90_MEMORY`: `.nexus/memory.db` (SQLite + FTS5), `session-handoff.md` (caveman-compressed), `user-model.yaml` (Honcho-style).
- **1 lightweight utility inside 00_CORE**: `00_CORE/graph/` — adapter to the `code-review-graph` MCP plugin (with native lite fallback).
- **CLI scripts** added: `nexus stats`, `nexus compress`, `nexus shrink`, `nexus crew gc`, `nexus crew doctor`, `nexus forensics`, `nexus verify-work`, `nexus discuss-phase`, `nexus graph`, `nexus plugin install/uninstall/health/list`, `nexus customize <engine>`, `nexus validate <engine|all>`, `nexus compress --validate`, `nexus shard <doc>`, `nexus index <folder>`.
- **`customize.yaml` declaration** in every engine root: lists which fields/arrays/sections are overridable.
- **Direct user request answered**: project memory logs are caveman-compressed (~46% smaller) with `.original.yaml` backup preserved per innovation #19. Now optionally hardened by round-trip validation (#27).
- **Engine totals**: 3 META + 22 domain + 4 operator = 29 SKILLs. Plus `0P_PLUGINS/` thin adapter (utility, not full engine). 4 new subagents. No Builder Layer.
- **CHANGELOG.md "Pattern provenance"** section attributes Layer-2 patterns to BMAD without exposing BMAD branding in NEXUS engine names.

## Risk Register & Mitigation Plan (addresses honest-POV concerns)

Each risk identified in honest assessment + concrete mitigation. Build of each engine MUST honor its mitigation.

### Risk-to-mitigation matrix (the core fix)

| # | Risk | Severity | Mitigation | Where in build | Owner |
| --- | --- | --- | --- | --- | --- |
| R1 | **Plan is 2400+ lines — cognitive load** | High | Add `EXECUTIVE_SUMMARY.md` (1 page) at root + 1-page-per-engine cheat-sheet. Detailed plan becomes appendix only. | Phase 0 scaffold | All builders |
| R2 | **27 innovations stack abstractions** | High | Tier system: 8 Core / 11 Recommended / 8 Specialized. `nexus install --core-only` enables only 8 Tier-1; #25/#26/#27 are Tier-2 (recommended opt-in default — they pay for themselves quickly via override + validator + lossless guarantee). | Phase 1 META | `00_CORE` |
| R3 | **Aspirational vs runtime drift** | High | Phase 1 vertical slice (META + 03_PALETTE) MUST produce a real `tokens-color.json` from a real prompt before Phase 2 starts. Phase 1 = mandatory gate. | Phase 1 | All META engines |
| R4 | **Cold-start tax growing** | Medium-High | (a) Lazy-load Tier 2/3 innovations on first use, not on session start. (b) META layer hard-capped at 2k tokens loaded. (c) `nexus.standards.yaml.minimum-mode` disables all optional. (d) `0P_PLUGINS/` is opt-in — zero tokens unless user installs at least one Bucket-A plugin. | Phase 1 META + Phase 2 every engine | `00_CORE` + each engine |
| R5 | **Tries to be everything to everyone** | Medium | Sharpen positioning: "NEXUS = the contract-first, web-focused, self-improving meta-tool." Single differentiator: contracts. README doesn't sell breadth — sells contracts. Explicitly NOT competing with BMAD (Bucket C decision). | Phase 0 README | Plan author |
| R6 | **17-25 build sessions = drift** | Medium | (a) Phase 1 produces TEMPLATE that all subsequent engines copy. (b) Each session starts by `00_CORE` reading `90_MEMORY` for last-shipped state (dogfooding). (c) `SHIPPED.md` ledger updated each session. | Phase 1 + ongoing | All builders |
| R7 | **HERMES cold-start (no history to learn from)** | Medium | Ship `_baseline-improvements.yaml` seeded from the 6 Bucket-A/B reference repos' proven patterns. Day-1 HERMES has improvements to suggest, sourced from external. | Phase 1 META | `0H_HERMES` |
| R8 | **Project Memory abandonment** | Medium | (a) Every session's Phase-1 step in `00_CORE` reads `nexus.project.yaml` first — memory is on the critical path, not optional. (b) memory.db FTS5 makes "what did I decide?" queries fast — gives ongoing value. (c) `nexus health --memory-staleness` warns if memory not touched 14+ days. | Phase 1 | `90_MEMORY` |
| R9 | **Caveman glossary expansion** | Low-Medium | (a) Glossary is project-local (not global) → grows naturally. (b) HERMES proposes glossary additions when phrase recurs 3+ times — user approves per #15 protocol. (c) Lossless guarantee: if phrase NOT in glossary, NO compression — falls through unchanged. (d) Wrapped `caveman-compress` plugin handles canonical compression; native lite fallback if plugin missing. | Phase 1 META | `90_MEMORY` + `0H_HERMES` + `0P_PLUGINS` |
| R10 | **25 engines unfindable** | Medium | (a) `00_CORE` routing matrix does automatic engine selection — user doesn't have to pick. (b) `ENGINE_CHEATSHEET.md` (1 page) lists all 25 + their primary intent. (c) Maturity heat-map shows weakest layer so user knows where to focus. | Phase 0 + Phase 1 | `00_CORE` |
| R11 | **Framework noise / "waterfall with AI" / Layer-1 BMAD leak** | Medium | (a) Tier system (R2). (b) Bucket-C decision: NEXUS explicitly does not bundle BMAD Layer-1 (12 personas, 4-phase methodology, 34 guided workflows, agent menu codes, BMad Builder, module marketplace). Layer-2 patterns (validators, reviewers, overrides, checkpoint-preview, elicitation, shard, index) ARE absorbed in Bucket B' but rebranded as NEXUS-native. (c) `no-bmad-layer1-shape.test.mjs` greps the entire codebase for forbidden patterns: persona names (Mary/John/Winston/Amelia/Sally/Paige), agent menu codes (CP/DS/CA/QD/etc.), "party mode", "nexus next", "NBB", "Engine Builder", "BMad Builder", "module marketplace". CI fails on any match. (d) BMAD attribution in `CHANGELOG.md` "Pattern provenance" section only — no BMAD branding in engine names, contracts, or user-facing CLI. | Phase 0+1 | Plan author |
| R12 | **Subagent token overrun (innovation #21)** | Low-Medium | Hard ceiling 1500 tokens/subagent enforced by `0A_ANTISLOP`. Test `subagent-token-budget.test.mjs` blocks shipping any subagent that exceeds. | Phase 2 | `0A_ANTISLOP` + each subagent owner |
| R13 | **Tree-sitter graph overhead on tiny changes** | Low | `00_CORE` decides per-task: changeset < 3 files in same module → skip graph. Else use it. Plugin lazy-spawns CGR daemon only when needed. | Phase 3 #22 | `00_CORE` graph adapter |
| R14 | **HERMES proposes too many low-value changes** | Low | Confidence tier filter (only Tier-D and Tier-R proposals surface by default; Tier-E hidden until requested). Plus per-project `hermes-config.proposal-noise-floor`. | Phase 1 META | `0H_HERMES` |
| R15 | **Project Memory merge conflicts in team settings** | Low | `90_MEMORY` uses git merge model — conflict markers in YAML; `nexus project resolve` interactive 3-way merge. | Phase 1 MEMORY | `90_MEMORY` |
| R16 | **Verify-Work UAT fatigue** | Low | UAT only fires for `feature` intents, not `simple-fix` or `audit`. User can `nexus verify-work --skip` if confident. | Phase 3 #23 | `00_CORE` |
| R17 | **Plugin missing or version-incompatible (Bucket A)** | Low-Medium | `0P_PLUGINS` runs health-check on every plugin at session start. If absent or version-mismatch: log `[plugin-fallback]` to memory, switch to native lite implementation, continue. No hard breakage. Test `plugin-fallback-graceful.test.mjs` covers all 3 plugins. | Phase 1 META | `0P_PLUGINS` |

### Risk-to-innovation map (which innovations directly mitigate which risks)

```mermaid
graph LR
    R1[R1: Plan size] --> ExSum[Executive Summary]
    R2[R2: Innovation stacking] --> Tier[Tier system]
    R3[R3: Drift] --> P1Gate[Phase 1 Gate]
    R4[R4: Cold start] --> Lazy[Lazy-load + cap + opt-in plugins]
    R5[R5: Identity] --> Pos[Positioning + Bucket-C decision]
    R6[R6: Build drift] --> Tmpl[Template + memory-on-critical-path + ledger]
    R7[R7: HERMES cold start] --> Seed[Baseline improvements]
    R8[R8: Memory abandonment] --> Critical[Memory on critical path + FTS5 + staleness warn]
    R9[R9: Glossary] --> Local[Project-local + lossless fallback]
    R10[R10: Discoverability] --> Routing[Routing matrix + cheatsheet + heat-map]
    R11[R11: Framework noise] --> NoBmad[Bucket-C decision + tier system]
    R12[R12: Subagent overrun] --> Cap[Hard ceiling]
    R13[R13: Graph overhead] --> Smart[Smart skip + lazy daemon]
    R14[R14: HERMES noise] --> Filter[Tier filter]
    R15[R15: MEMORY conflict] --> Merge[3-way merge]
    R16[R16: UAT fatigue] --> Skip[Skip on simple-fix]
    R17[R17: Plugin missing] --> Fallback[Health-check + native lite fallback]
```

### "How to Solve Everything" — concrete next-actions per risk

The user's question was "how can solve those issues — I guess there is a way." There is. Here's the action register:

1. **R1**: First file built in Phase 0 is `EXECUTIVE_SUMMARY.md`. 1 page. If it can't fit, the plan IS too big.
2. **R2**: First file in `00_CORE/contracts/` is `tier-policy.yaml` declaring which innovations are Tier 1/2/3. Lock it in before any code.
3. **R3**: Phase 1 acceptance test is concrete: "given input X, produce file `tokens-color.json` matching schema, audit log records compressed entry, HERMES queues 1 proposal." If any of those 3 fail, do NOT start Phase 2.
4. **R4**: `00_CORE/SKILL.md` has a hard token budget of 480 (pro mode). Lazy-loader `lib/lazy.mjs` enforces.
5. **R5**: README opens with "NEXUS APEX is the contract-first web-dev meta-tool. Other tools are workflows; we are contracts." First 3 sentences.
6. **R6**: `00_CORE/templates/engine-skeleton/` — Phase 1's `03_PALETTE` is built FROM this template, not freehand. Every Phase 2 engine copies + customizes.
7. **R7**: `0H_HERMES/contracts/baseline-improvements.yaml` ships with 30+ proven patterns (caveman compression suggestions, contract validation gaps, common security misses, etc.) extracted from reference repos.
8. **R8**: `00_CORE` Phase-1 step explicitly reads `nexus.project.yaml` first — memory is on the critical path of every session, not a side artifact. Plus `nexus health --memory-staleness` warns at 14 days.
9. **R9**: `90_MEMORY/lib/caveman-adapter.mjs` has explicit fallback: `if (glossary.has(phrase)) compress(); else passthrough();`. Test verifies passthrough works whether using wrapped `caveman-compress` plugin or native lite.
10. **R10**: Engine cheat-sheet `ENGINE_CHEATSHEET.md` shipped in Phase 0 — single page, one line per engine, alphabetical + by-layer indexes. Plus routing matrix in `00_CORE` does automatic engine selection — user doesn't have to know which engine to invoke.
11. **R11**: Bucket-C decision documented in CONVENTIONS.md: NEXUS does not bundle BMAD-style 34 workflows or persona cosmetics. The 22 domain engines + their contract chain ARE the workflow. Test `no-bmad-shape.test.mjs` greps for forbidden patterns (named personas, persona-prompts, bmad-* references).
12. **R12**: ANTI-SLOP gate `subagent-output-budget` runs on every subagent invocation; CI fails if any subagent > 1500 tokens.
13. **R13**: `00_CORE/graph/decide-use-graph.mjs` returns boolean; tested against fixture changesets. Plugin daemon spawned lazily only when `decide-use-graph` returns true.
14. **R14**: HERMES queue UI defaults to "show Tier-D+R only" — user can `--show-all` to see Tier-E.
15. **R15**: `90_MEMORY/lib/yaml-merge.mjs` implements 3-way merge with conflict markers; tested against synthetic team conflict fixture.
16. **R16**: `00_CORE/orchestration/verify-work-trigger.mjs` returns boolean; only true for `feature` intent class.
17. **R17**: `0P_PLUGINS/lib/health.mjs` runs at session start; on failure, logs `[plugin-fallback]` to memory and switches adapter to native lite. Test `plugin-fallback-graceful.test.mjs` simulates plugin missing for each of the 3 Bucket-A plugins and asserts session continues with degraded fidelity (no crash, no missing-feature error).

**Every mitigation has a file address. None is hand-wavy.**

## NEXUS APEX v4 — Tree Graph (the full system at a glance)

```mermaid
graph TB
    Root[NEXUS_v4_APEX]
    Root --> Meta[META LAYER]
    Root --> Plug[PLUGIN ADAPTERS Bucket A]
    Root --> Mem[MEMORY LAYER]
    Root --> Domain[DOMAIN LAYERS]
    Root --> Op[OPERATOR LAYER]

    Meta --> M00[00_CORE: Orchestration brain · 13-phase flow · routing matrix · maturity heat-map · graph adapter]
    Meta --> M0A[0A_ANTISLOP: Hard-blocks · 6 lifecycle hooks · prompt-injection scan · path-traversal · scope-reduction]
    Meta --> M0H[0H_HERMES: Self-improvement · 8-step proposal · per-change approval · seed triggers · nudges]

    Plug --> P0P[0P_PLUGINS: Install/health/version-pin/contract-adapt for caveman + code-review-graph + CCK · native lite fallback]

    Mem --> Mem90[90_MEMORY: nexus.project.yaml · memory.db FTS5 · graph.db · session-handoff · user-model · seeds/threads]

    Domain --> Intel[INTELLIGENCE]
    Domain --> Design[DESIGN SYSTEM]
    Domain --> Iface[INTERFACE]
    Domain --> Eng[ENGINE]
    Domain --> Hard[HARDENING]
    Domain --> Deliver[DELIVERY]
    Domain --> Growth[GROWTH]

    Intel --> E01[01_FORGE: PRD · JTBD · Persona · IA · navigation · friction]
    Intel --> E02[02_INSIGHT: Event taxonomy · CRO · A/B testing · funnel design]

    Design --> E03[03_PALETTE: OKLCH · 12-step scales · harmony · cultural · shadows · data-viz]
    Design --> E04[04_TYPE: Modular scale · fluid clamp · pairing · loading · multilingual]
    Design --> E05[05_MOTION: 12 principles · View Transitions · Intersection · stagger · parallax]

    Iface --> E06[06_LAYOUT: Viewport units · named zones · orientation · foldable · print]
    Iface --> E07[07_COMPONENTS: 3-tier tokens · anatomy · state-mgmt tree · slot architecture]
    Iface --> E08[08_A11Y: WCAG 2.2 AA · POUR · keyboard nav · ARIA · live regions · axe CI]

    Eng --> E09[09_BUILD: Next 15 RSC · commerce · email · i18n · monorepo]
    Eng --> E10[10_API: REST · GraphQL · tRPC · versioning · error envelope]
    Eng --> E11[11_DATA: 3NF · indexing · N+1 · DataLoader · sharding · pool]
    Eng --> E12[12_SYNC: Realtime · CRDT · local-first · offline queue · webhooks]
    Eng --> E13[13_AI: RAG · agents · embeddings · vector DB]
    Eng --> E14[14_EVAL: Golden sets · LLM-as-judge · hallucination · prompt versioning · cost routing]

    Hard --> E15[15_SECURE: 11-layer · CSP · WAF · JWT-ABAC · file upload · encryption]
    Hard --> E16[16_PERFORM: CWV · image pipeline · bundle · caching · edge · Speculation · Workers · WASM]
    Hard --> E17[17_GOVERN: Debugging · GDPR DSAR · retention · runbooks · incidents]
    Hard --> E18[18_TEST: Testing Trophy · static analysis · visual reg · a11y CI]

    Deliver --> E19[19_SHIP: CI · blue-green · canary · IaC · vault · feature flags · rollback]
    Deliver --> E20[20_OBSERVE: 3 pillars · OpenTelemetry · RUM · synthetic · Sentry · SLO]

    Growth --> E21[21_SEO: Crawl budget · sitemap · URL · hreflang · pillar-cluster · schema]
    Growth --> E22[22_GEO: AI crawlers · citations · question-first · entity · llms.txt · AEO]

    Op --> O90Note[90_MEMORY moved out to MEMORY LAYER]
    Op --> O91[91_PORTFOLIO: Personal-site patterns]
    Op --> O92[92_FREELANCE: Client-work patterns]
    Op --> O93[93_MOBILE: Native-only · cross-ref to 06_LAYOUT for web]
```

## Engine List with Risk-on-the-Right (the requested format)

Each engine, what it owns, primary contract, dependencies, top risk, mitigation. **29 SKILL entries (3 META + 22 domain + 4 operator) plus 1 thin META utility (`0P_PLUGINS`, not a full engine).**

### META Layer (always loaded — ~2k token budget total; `0P_PLUGINS` adds ~150 tokens only when plugins installed)

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `00_CORE` | Orchestration · routing · maturity · graph adapter | `session-manifest.md` | nothing | R4 cold-start tax | 480 tk hard cap (pro); lazy-load Tier 2/3 via `lib/lazy.mjs` |
| 2 | `0A_ANTISLOP` | Hard-blocks · 6 hooks · injection scan · scope detection · 4 review subagents (adversarial / edge-case / editorial-prose / editorial-structure) · diversity-of-thought doctrine | `gates.yaml` + `hooks-installed.log` + `_subagents/*.md` | 00_CORE, 0P_PLUGINS (CCK adapter optional) | R12 subagent overrun + R11 Layer-1 noise leak | Hard-ceiling 1500 tk per subagent; subagent-doctrine.md forbids LLM-roleplay; only Tier-1 gates ship by default; CCK plugin optional, native lite fallback; `no-bmad-layer1-shape.test.mjs` blocks persona/agent-code/Party-Mode/NBB patterns |
| 3 | `0H_HERMES` | Self-improvement loop · proposals · audit · nudges · seeds · elicitation methods · reconstructor subagent (innovation #27) | `improvement-proposals.yaml` + `_subagents/reconstructor.md` | 00_CORE, 90_MEMORY | R7 cold start + R14 noise | `baseline-improvements.yaml` ships seeded; Tier-D+R filter on by default; elicitation-method library deepens proposals before surfacing |
| 3.5 | `0P_PLUGINS` (utility) | Install/uninstall/health/version-pin/contract-adapt for Bucket-A plugins · native fallback registry | `plugin-registry.yaml` + 3 contract adapters | 00_CORE | R17 plugin missing/incompatible | Health check at session start; `[plugin-fallback]` log entry; native lite implementations for all 3 plugins |

### MEMORY Layer (loaded per-session — ~1.5k tokens when active)

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | `90_MEMORY` | `nexus.project.yaml` (incl. critical-implementation-rules section) · memory.db FTS5 · graph.db · handoff · seeds · threads · round-trip validation | `nexus.project.yaml` + `memory.db` schema + `validation-report.md` (innovation #27) | 00_CORE, 0A_ANTISLOP, 0H_HERMES, 0P_PLUGINS (caveman adapter) | R8 abandonment + R9 glossary + R15 merge conflicts + R17 plugin missing | Memory on Phase-1 critical path of every session; lossless caveman fallback (structural via glossary + empirical via #27 round-trip); 3-way YAML merge; staleness warning at 14 days; critical-implementation-rules auto-loaded by every engine |

### INTELLIGENCE Layer (~1k tokens lite, ~3k pro)

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | `01_FORGE` | PRD · JTBD · persona · IA · navigation · friction map · CLAUDE.md | `prd.md` + `persona.json` + `jtbd.json` | 90_MEMORY | "Generic PRDs that don't differ across projects" | Reads `nexus.project.yaml.brand` + persona FIRST; no PRD without project-context fingerprint |
| 6 | `02_INSIGHT` | Analytics taxonomy · CRO · A/B · CTA psych · funnel | `events.ts` (typed union) + `funnel.json` | 01_FORGE | "Event taxonomy drift across features" | Schema versioning via `events.v1.ts` + migration policy; ANTI-SLOP gate detects new untyped events |

### DESIGN SYSTEM Layer

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 7 | `03_PALETTE` | OKLCH · 12-step · harmony · cultural · shadows · gradients · data-viz | `tokens-color.json` (semantic + primitive) | 01_FORGE, 90_MEMORY | "Token churn re-running palette regenerates all colors" | Memory-anchor: reads existing accent from `nexus.project.yaml.design-tokens.colors`; never overwrites without HERMES proposal |
| 8 | `04_TYPE` | Modular scale · fluid clamp · pairing · loading · multilingual · kerning | `tokens-type.css` + `font-loading.html` | 03_PALETTE, 90_MEMORY | "system-ui guess unsafe on macOS" (pretext insight) | Hard-block on `system-ui` in production fluid scale; named-font requirement enforced |
| 9 | `05_MOTION` | 12 principles · View Transitions · Intersection · parallax · stagger | `tokens-motion.css` | 03_PALETTE, 04_TYPE | "Animations break prefers-reduced-motion" | Test enforces every animation token has `@media (prefers-reduced-motion: reduce)` companion |

### INTERFACE Layer

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | `06_LAYOUT` | Viewport units (svh/lvh/dvh/cqw) · named zones · orientation · foldable · print | `viewport.css` + `print.css` | 04_TYPE | "100vh broken on mobile" | dvh enforced in templates; lvh fallback documented; iOS Safari test in CI |
| 11 | `07_COMPONENTS` | 3-tier tokens · anatomy · state-mgmt tree · slot architecture · error/loading states | `tokens-component.css` + `component-schema.zod.ts` | 03_PALETTE, 04_TYPE, 05_MOTION, 06_LAYOUT, 08_A11Y | "Component sprawl: 200+ shadcn imports" | Component registry contract caps complexity; ANTI-SLOP detects unused imports |
| 12 | `08_A11Y` | WCAG 2.2 AA · POUR · keyboard · ARIA · live regions · focus mgmt | `a11y-checklist.json` + `aria-patterns.json` | 07_COMPONENTS | "axe-core warnings ignored" | Hard-fail in CI; per-component a11y test required for ship |

### ENGINE Layer

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 13 | `09_BUILD` | Next 15 RSC · commerce · email · i18n · monorepo · state-mgmt | `app-structure.json` (RSC tree, route map) | 07_COMPONENTS, 10_API, 11_DATA | "RSC vs client-component decision drift" | Decision-Trace artifact (innovation #13) records the trade-off explicitly; `00_CORE` runs PALETTE+A11Y+PERFORM in sequence and merges their veto-flags into a single Decision-Trace the user resolves |
| 14 | `10_API` | REST · GraphQL · tRPC · versioning · error envelope · auth | `openapi.yaml` (3.1) or `trpc.ts` + `error-codes.ts` | 11_DATA, 15_SECURE | "Versioning chaos / breaking changes" | Contract diff detection + backwards-compat test in 18_TEST |
| 15 | `11_DATA` | 3NF · indexing · N+1 · DataLoader · sharding · pool | `schema.prisma` + `index-plan.json` + `migrations/` | 15_SECURE | "Schema drift: ORM changes without migration" (GSD insight) | ANTI-SLOP gate: reject commits modifying ORM types without paired migration file |
| 16 | `12_SYNC` | Realtime · CRDT · local-first · offline queue · webhooks · jobs | `realtime-channels.json` + `queue-jobs.ts` | 11_DATA, 20_OBSERVE | "Webhook idempotency missed" | Pre-built `webhook-handler.template.ts` with idempotency key check + retry policy |
| 17 | `13_AI` | RAG · agents · embeddings · vector DB · prompts versioning | `prompts.versioned.json` + `rag-config.yaml` | 14_EVAL, 20_OBSERVE | "Prompt drift breaks evals" | Tied to 14_EVAL — every prompt change must pass golden set |
| 18 | `14_EVAL` | Golden sets · LLM-as-judge · hallucination · cost routing · prompt eval | `golden-set.jsonl` + `eval-thresholds.json` | 13_AI | "Eval set staleness" | Memory-tracked eval freshness; HERMES nudges refresh after 30 days |

### HARDENING Layer

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 19 | `15_SECURE` | 11-layer · DNS · TLS · CSP · WAF · JWT-ABAC · file upload · encryption · vault · audit | `csp.txt` + `headers.json` + `threat-model.md` | 10_API, 11_DATA, 19_SHIP | "CSP unsafe-inline because Stripe.js" | Nonce-based CSP template; Stripe.js adapter with nonce injection documented |
| 20 | `16_PERFORM` | CWV · image pipeline · bundle · caching · edge · Speculation · Workers · WASM | `budget.json` (Lighthouse CI) + `preload-plan.html` | 09_BUILD, 19_SHIP | "Lighthouse CI noise / flaky" | RUM-anchored budgets (CrUX field data) override synthetic; CrUX integration in 20_OBSERVE |
| 21 | `17_GOVERN` | Debugging · GDPR DSAR · retention · runbooks · incidents | `runbook.md` + `incident-template.md` | 20_OBSERVE | "Runbooks rot — no one updates" | Memory-tracked runbook last-touched; HERMES proposes refresh after 90 days |
| 22 | `18_TEST` | Testing Trophy · static analysis · visual reg · a11y CI · risk-based | `coverage.json` + `playwright.config.ts` | All engines | "Tests as ceremony, not signal" | Risk-based test strategy from CCK code-reviewer subagent; coverage thresholds tied to risk score |

### DELIVERY Layer

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 23 | `19_SHIP` | CI · blue-green · canary · IaC · vault · feature flags · rollback | `pipeline.yaml` + `iac/*.tf` + `rollback-plan.md` | 15_SECURE, 16_PERFORM, 20_OBSERVE | "Rollback plan untested" | Synthetic rollback test in CI; rollback dry-run gate before production deploy |
| 24 | `20_OBSERVE` | 3 pillars · OpenTelemetry · RUM CrUX · synthetic · Sentry · PII scrub · SLO · anomaly | `instrumentation.ts` + `slo.yaml` | 17_GOVERN | "PII leakage in logs" | Pre-built scrubber template; ANTI-SLOP gate scans log statements for known PII fields |

### GROWTH Layer

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| 25 | `21_SEO` | Crawl budget · sitemap · URL · hreflang · pillar-cluster · schema · cannibalization · freshness | `sitemap.xml` + `schema-org/*.json` | 09_BUILD | "Schema markup drift across pages" | Per-page-type schema template; per-page-type schema test in CI |
| 26 | `22_GEO` | AI crawlers · opt-in/out · citations · question-first · density · entity · AEO · llms.txt | `llms.txt` + `ai-crawler-allowlist.txt` + `entity-map.json` | 21_SEO | "AI crawler ecosystem changes weekly" | Stack-lock includes AI-crawler-version pin; HERMES nudges refresh on quarterly review |

### OPERATOR Layer (legacy from v3 — native-only contexts, kept as-is)

| # | Engine | Owns | Primary Contract | Depends On | Top Risk | Mitigation |
| --- | --- | --- | --- | --- | --- | --- |
| OP1 | `91_PORTFOLIO` | Personal-site patterns | `portfolio-config.json` | 01_FORGE | "Overlaps with web engines" | Clearly marked "personal site only"; web engines remain primary path |
| OP2 | `92_FREELANCE` | Client-work patterns | `client-brief.md` | 01_FORGE | Same | Same |
| OP3 | `93_MOBILE` | Native-only | `mobile-config.json` | — | "Confused with web responsive" | README explicit: cross-ref to `06_LAYOUT` for web responsive needs |

### Innovation-to-engine ownership map

| Innovation | Owner engine(s) |
| --- | --- |
| #1 Contract-First | All engines |
| #2 Provenance Trail | All engines |
| #3 Confidence Tiering | All engines |
| #4 Single-Command Gate | `00_CORE` + `scripts/nexus-gate.mjs` |
| #5 Glyph Compression | All engines (in SKILL.md) |
| #6 Token Budget Headers | All engines (in genome) |
| #7 Adaptive Modes | `00_CORE` |
| #8 Engine Genome | All engines |
| #9 Failure-Mode Encyclopedia | All engines |
| #10 Anti-Pattern Library | All engines |
| #11 Stack Lock | `00_CORE` + `nexus.lock.yaml` |
| #12 Maturity Heat-Map | `00_CORE` |
| #13 Reasoning Trace | All engines |
| #14 ANTI-SLOP | `0A_ANTISLOP` |
| #15 HERMES | `0H_HERMES` |
| #16 Style Reference | `_style-reference/` + all design engines |
| #17 Engine Modularity | `00_CORE` + `nexus.installed.yaml` |
| #18 Project Memory | `90_MEMORY` |
| #19 Caveman Compression | `90_MEMORY` (via `0P_PLUGINS` caveman adapter) |
| #20 Lifecycle Hooks | `0A_ANTISLOP` (CCK adapter optional via `0P_PLUGINS`) |
| #21 Specialist Subagents | All engines (each owns subset) |
| #22 Tree-sitter Graph | `00_CORE/graph/` (via `0P_PLUGINS` code-review-graph adapter) |
| #23 Verify-Work UAT (5-step concern-ordered) | `00_CORE` + `scripts/verify-work.mjs` |
| #24 Seeds/Threads | `90_MEMORY` |
| #25 Engine Customization Layer | `00_CORE/lib/resolve-customization.mjs` + `nexus.custom/` + every engine's `customize.yaml` |
| #26 Two-Pass Contract Validator | `00_CORE` + `scripts/validate-contracts.mjs` (Pass 1) + `scripts/validate-contracts-inference.mjs` (Pass 2) + `00_CORE/resources/validator-rules.md` |
| #27 Lossless Compression Proof | `90_MEMORY` + `scripts/round-trip-validate.mjs` + `0H_HERMES/_subagents/reconstructor.md` |

Every engine has a clear job. Every innovation has a clear owner. Every risk has a concrete mitigation tied to a specific file.

## Architecture (8 layers, 25 engines: 3 META + 22 domain)

```mermaid
graph TB
    subgraph MetaLayer [META LAYER - the wrap-around]
        Core[00_CORE: Orchestration Brain]
        Anti[0A_ANTISLOP: Preventive Quality Guardrails]
        Hermes[0H_HERMES: Self-Improvement Loop]
    end

    Core <--> Anti
    Core <--> Hermes
    Anti <--> Hermes

    subgraph IntelLayer [INTELLIGENCE]
        F01[01_FORGE: UX IA JTBD PRD]
        F02[02_INSIGHT: Analytics CRO event taxonomy]
    end

    subgraph DesignLayer [DESIGN SYSTEM]
        F03[03_PALETTE: OKLCH harmony cultural psych]
        F04[04_TYPE: Modular scale fluid font loading]
        F05[05_MOTION: 12 principles View Transitions]
    end

    subgraph InterfaceLayer [INTERFACE]
        F06[06_LAYOUT: Viewport zones responsive]
        F07[07_COMPONENTS: 3-tier tokens anatomy state]
        F08[08_A11Y: POUR keyboard ARIA]
    end

    subgraph EngineLayer [ENGINE]
        F09[09_BUILD: Next 15 RSC commerce email]
        F10[10_API: REST GraphQL tRPC versioning]
        F11[11_DATA: Schema indexes scaling]
        F12[12_SYNC: Realtime offline queues CRDTs]
        F13[13_AI: RAG agents AI SDK]
        F14[14_EVAL: LLM evals golden sets]
    end

    subgraph HardenLayer [HARDENING]
        F15[15_SECURE: 11-layer security]
        F16[16_PERFORM: CWV edge caching]
        F17[17_GOVERN: Evidence debugging compliance]
        F18[18_TEST: Trophy visual reg a11y CI]
    end

    subgraph DeliverLayer [DELIVERY]
        F19[19_SHIP: CI CD blue-green IaC]
        F20[20_OBSERVE: Logs metrics traces RUM]
    end

    subgraph GrowthLayer [GROWTH]
        F21[21_SEO: Technical crawl budget intl]
        F22[22_GEO: LLM citation entity AEO]
    end

    MetaLayer --> IntelLayer
    MetaLayer --> DesignLayer
    MetaLayer --> InterfaceLayer
    MetaLayer --> EngineLayer
    MetaLayer --> HardenLayer
    MetaLayer --> DeliverLayer
    MetaLayer --> GrowthLayer

    IntelLayer --> DesignLayer
    DesignLayer --> InterfaceLayer
    InterfaceLayer --> EngineLayer
    EngineLayer --> HardenLayer
    HardenLayer --> DeliverLayer
    DeliverLayer --> GrowthLayer

    GrowthLayer -.session log.-> Hermes
    Hermes -.proposes amendments.-> MetaLayer
```

The **META LAYER** wraps every domain engine: `00_CORE` orchestrates, `0A_ANTISLOP` blocks bad outputs before they happen, `0H_HERMES` learns from completed sessions and proposes improvements. All 22 domain engines are observed by all three.

Plus carried over from v3 in a separate **OPERATOR_LAYER** (zero feature loss): `90_MEMORY`, `91_PORTFOLIO`, `92_FREELANCE`, `93_MOBILE` (native RN — clearly marked NOT web).

## The 27 APEX Innovations (first-in-history)

### Innovation tier system (anti-bloat policy)

To address framework-noise risk, innovations are tiered. Only **Tier 1 (Core)** ships by default. Tier 2/3 are opt-in via `nexus.installed.yaml`. This keeps cold-start cost minimal for new users.

| Tier | Innovations | Default state | Cold-start cost |
| --- | --- | --- | --- |
| **Tier 1: Core (always on)** | #1 Contract-First, #2 Provenance Trail, #4 Single-Command Gate, #7 Adaptive Modes, #14 ANTI-SLOP, #15 HERMES, #18 Project Memory, #19 Caveman Compression | Active immediately on `nexus install` | ~2k tokens |
| **Tier 2: Strongly Recommended (opt-in default)** | #3 Confidence Tiering, #5 Glyph Compression, #6 Token Budgets, #8 Engine Genome, #11 Stack Lock, #12 Maturity Heat-Map, #16 Style Reference, #17 Engine Modularity, #20 Lifecycle Hooks, **#25 Engine Customization Layer**, **#26 Two-Pass Contract Validator** | Asked during `nexus install --interactive` | +~3k tokens if all enabled |
| **Tier 3: Specialized (opt-in only)** | #9 Failure-Mode Encyclopedia, #10 Anti-Pattern Library, #13 Reasoning Trace, #21 Specialist Subagents (incl. 4 new BMAD-derived reviewers), #22 Tree-sitter Graph, #23 Verify-Work UAT (5-step concern-ordered), #24 Seeds/Threads, **#27 Lossless Compression Proof** | Manually enabled per project | +~4.5k tokens if all enabled |

A new user runs `nexus install --core-only` and gets ~2k token overhead. Power users opt into more. **This is the central solution to the cold-start tax risk.**

**Why #25 and #26 are Tier-2 (recommended), not Tier-3:**
- #25 Engine Customization Layer — pays for itself the first time a user wants to tweak any engine for their project (which happens early). Zero cost when no overrides exist.
- #26 Two-Pass Contract Validator — 16 deterministic rules (was 14; +STEP-08 step-file naming + STEP-09 no-forward-load) run as fast CI check (no LLM calls). The 14 inference rules (was 13; +STEP-10 stepsCompleted handler check) are opt-in for higher fidelity. Total 30-rule catalog. Catches contract drift early before it cascades.

**Why #27 is Tier-3 (specialized):**
- Round-trip validation spawns a reconstructor subagent → real token cost (~1500 tk per validation). Worth it for critical compressed artifacts; overkill for routine session logs.

The first 7 are the foundation. Innovations 8–13 push past v2.0 Elite Blueprint. Innovations 14–16 add ANTI-SLOP guardrails, HERMES self-improvement, and a Style Reference Pack. Innovations 17–18 (added per user feedback) add **Engine Modularity** (plug-in architecture for adding/removing engines post-build) and **Project Memory** (long-term `nexus.project.yaml` that every engine reads/writes — so when you say "jade gold + Philosopher font + e-commerce", every engine remembers). Innovations 19–24 absorb proven patterns from Bucket-A plugins (caveman, code-review-graph, claude-capsule-kit) and Bucket-B references (hermes-agent, get-shit-done). Innovations 25–27 absorb proven patterns from BMAD Layer 2 (validator catalog, override layer, round-trip validation) — Layer 1 of BMAD remains explicitly out of scope. **A round-2 BMM-skills audit added 7 further infrastructure patterns that fold into existing innovations** (no new innovation count): persistent-facts + 3 lifecycle hooks (#25), OLD/NEW/Rationale display + Approve/Edit/Skip menu + scope-tags + blocking proposals + effectiveness-tracker (#15), step-file architecture STEP-08/09/10 (#26), 5-button verify-work menu (#23). None of these exist in any public skill engine.

### 1. Contract-First Pipeline
Each engine emits a typed artifact the next consumes. Every artifact is JSON-schema-validated by `00_CORE` before downstream engines execute. No hand-off ambiguity.

**Encapsulation enforcement (PATH-05 rule, BMAD Layer 2-derived):** an engine must NEVER reach into another engine's internal files (`templates/`, `_subagents/`, `resources/`, step files). Only `contracts/*` artifacts are public. Other engines reference an engine as a unit via `engine:01_FORGE`, never via `01_FORGE/templates/prd.template.md`. Validator (#26) enforces this with rule `path-encapsulation`.

**Invocation language (REF-03 rule, BMAD Layer 2-derived):** when one engine references another, the language must be "invoke" / "activate" / "launch" — not "read" / "follow" / "execute". This distinguishes engine-as-unit from file-as-document. Validator rule `invoke-language`.

| Engine | Emits | Consumed by |
|---|---|---|
| `01_FORGE` | `contracts/prd.md` + `contracts/persona.json` + `contracts/jtbd.json` | INSIGHT, PALETTE, COMPONENTS, BUILD |
| `02_INSIGHT` | `contracts/events.ts` (typed event union) + `contracts/funnel.json` | OBSERVE, BUILD, GEO |
| `03_PALETTE` | `contracts/tokens-color.json` (OKLCH 12-step) + `contracts/elevation.json` + `contracts/data-viz.json` | TYPE, COMPONENTS, MOTION |
| `04_TYPE` | `contracts/tokens-type.css` (clamp scale) + `contracts/font-loading.html` | COMPONENTS, LAYOUT, PERFORM |
| `05_MOTION` | `contracts/tokens-motion.css` (durations + easings) | COMPONENTS, A11Y |
| `06_LAYOUT` | `contracts/viewport.css` (named zones) + `contracts/print.css` | COMPONENTS |
| `07_COMPONENTS` | `contracts/tokens-component.css` + `contracts/component-schema.zod.ts` | BUILD, TEST |
| `08_A11Y` | `contracts/a11y-checklist.json` + `contracts/aria-patterns.json` | TEST, BUILD |
| `09_BUILD` | `contracts/app-structure.json` (RSC tree, route map) | API, TEST, SHIP |
| `10_API` | `contracts/openapi.yaml` (3.1) or `contracts/trpc.ts` + `contracts/error-codes.ts` | DATA, SECURE, TEST |
| `11_DATA` | `contracts/schema.prisma` + `contracts/index-plan.json` + `contracts/migrations/*.sql` | SECURE, PERFORM |
| `12_SYNC` | `contracts/realtime-channels.json` + `contracts/queue-jobs.ts` | OBSERVE, SECURE |
| `13_AI` | `contracts/prompts.versioned.json` + `contracts/rag-config.yaml` | EVAL, OBSERVE |
| `14_EVAL` | `contracts/golden-set.jsonl` + `contracts/eval-thresholds.json` | TEST, OBSERVE |
| `15_SECURE` | `contracts/csp.txt` + `contracts/headers.json` + `contracts/threat-model.md` | SHIP, OBSERVE |
| `16_PERFORM` | `contracts/budget.json` (Lighthouse CI) + `contracts/preload-plan.html` | BUILD, SHIP |
| `17_GOVERN` | `contracts/runbook.md` + `contracts/incident-template.md` | SHIP, OBSERVE |
| `18_TEST` | `contracts/coverage.json` + `contracts/playwright.config.ts` | SHIP |
| `19_SHIP` | `contracts/pipeline.yaml` + `contracts/iac/*.tf` + `contracts/rollback-plan.md` | OBSERVE |
| `20_OBSERVE` | `contracts/slos.yaml` + `contracts/dashboards.json` + `contracts/alert-rules.yaml` | GOVERN |
| `21_SEO` | `contracts/sitemap.xml` + `contracts/schema.jsonld` + `contracts/keyword-map.json` | GEO |
| `22_GEO` | `contracts/llms.txt` + `contracts/entity-map.json` + `contracts/faq.jsonld` | — |

### 2. Provenance Trail
Every rule cites its source inline so audit becomes a `grep`:
```
▣ proximity ratio ≥ 1:2.5  [src: gestalt#proximity, Detailed_Info#M01.1.3, ux-laws.md§2]
▣ OKLCH only — never HSL    [src: Detailed_Info#M02.1, oklch.com]
▣ JWT 15min/7d split        [src: Detailed_Info#M08.6, RFC7519]
```

### 3. Confidence Tiering
Every recommendation tagged with one of three levels so users know when to trust vs validate:
- `[DEFINITIVE]` — established standard, no exception (e.g. "TypeScript strict mode")
- `[RECOMMENDED]` — strong default, document if deviating (e.g. "TanStack Query for server state")
- `[EXPERIMENTAL]` — emerging, validate before committing (e.g. "View Transitions API for cross-page")

### 4. Single-Command Quality Gate
`npx nexus gate --all` runs every gate from every engine in one pass. CI integration is one line. Each engine declares its gates in `_genome.yaml`, `nexus-gate.mjs` aggregates and runs them.

### 5. Glyph-Compressed Rules
Replace verbose markdown with symbol shorthand. The full glyph table:

```
TIER:        ▣ DEFINITIVE   ▤ RECOMMENDED   △ EXPERIMENTAL   ⛔ NEVER
FLOW:        → leads to     ⇄ pairs with    ⤴ escalates to   ⊰ delegates to
ACTION:      ⊕ add          ⊖ remove        ⊗ replace        ⊘ skip
STATE:       ✓ verified     ✗ failed        ◐ partial        ◯ pending
SCOPE:       ⌂ project      ⌘ session       ⎈ runtime        ⏱ build-time
PROVENANCE:  [src: ...]     [conf: D|R|E]   [budget: N]      [emits: artifact]
```

Cuts each engine's token cost by **30–40%** vs v3's verbose tables and prose.

### 6. Token-Budget Headers
Every `SKILL.md` declares its budget in frontmatter. `scripts/audit-tokens.mjs` runs in CI and fails the build if any engine exceeds its hard cap.

```yaml
token-budget:
  lite: 150
  pro: 480
  apex: 900
  hard-cap: 1000
```

### 7. Adaptive Modes (formal L1/L2/L3 progressive disclosure)
Each engine declares 3 progressively-deeper modes. `00_CORE` auto-selects based on task complexity score. User can force with `/mode apex`. Lite mode strips examples, pro is the default, apex loads full depth + provenance + examples.

**Formal naming aligned with [agentskills.io](https://agentskills.io) open standard** (BMAD Layer 2-absorbed):
- **L1 metadata** (~100 tokens, always loaded): `name` + `description` + a few discovery keywords. This is what `00_CORE` reads at session start to know an engine exists.
- **L2 instructions** (<5k tokens, on-trigger): `SKILL.md` body. Loaded only when the engine is invoked.
- **L3 resources** (unlimited, on-demand): `resources/` files + `templates/` + `_subagents/`. Loaded selectively as needed during execution.

The lite/pro/apex modes are NEXUS's per-engine depth selection within L2 — they choose how much of the SKILL body to load. L3 resources are always opt-in regardless of mode.

```
lite:  L1 + minimal L2 (rules table only, no examples, no prose)
pro:   L1 + standard L2 (rules + decision tables + 1-2 inline examples)
apex:  L1 + full L2 (provenance trail, alternatives, full code patterns) + L3 on demand
```

### 8. Engine Genome (`_genome.yaml`) — NEW
Each engine ships a machine-introspectable metadata file that `00_CORE` reads to plan execution. Like a `package.json` for skill engines — never done before.

```yaml
# 03_PALETTE/_genome.yaml
id: nexus-palette
version: 4.0.0
layer: design-system
lineage:
  v3-parent: 02_DESIGN
  v3-resources: [color-system.md, aesthetics.md]
  detailed-info-source: M02
inputs:
  required: [contracts/prd.md, contracts/persona.json]
  optional: [contracts/brand-brief.md]
outputs:
  - contracts/tokens-color.json
  - contracts/elevation.json
  - contracts/data-viz.json
exports:
  functions: [generateOklchScale, harmonyFromBrand, validateContrastWcag]
gates-contributed:
  - design-tokens-only
  - oklch-palette-validate
  - 60-30-10-ratio
  - cultural-conflict-check
depends-on: [00_CORE]
pairs-with: [04_TYPE, 05_MOTION, 07_COMPONENTS]
modes-available: [lite, pro, apex]
maturity-rubric:
  - "Has palette-color tokens defined → +2"
  - "All values in OKLCH → +2"
  - "12-step scale per color → +2"
  - "Cultural conflict audited → +2"
  - "60-30-10 ratio enforced → +2"
```

### 9. Failure-Mode Encyclopedia (`resources/failure-modes.md`) — NEW
Each engine ships a runbook mapping symptom → likely cause → diagnostic command → fix. Built-in Stack Overflow, with provenance.

```markdown
## Symptom: LCP > 4s on mobile [PERFORM]
Likely causes (ranked):
1. ▣ LCP image not preloaded — diagnose: DevTools > Performance > LCP element
   Fix: <link rel="preload" as="image" href="..." fetchpriority="high">
2. ▣ Font blocking text render — diagnose: Network tab, font request timing
   Fix: <link rel="preload" as="font" type="font/woff2" crossorigin>
3. ▤ TTFB > 600ms — diagnose: curl -w "@curl-format.txt" -o /dev/null URL
   Fix: Edge cache, ISR, or move to faster hosting
4. △ React hydration blocking paint — diagnose: React DevTools Profiler
   Fix: Move to RSC, lazy hydration boundary
```

### 10. Anti-Pattern Library (`resources/anti-patterns.md`) — NEW
Concrete failed examples + WHY they fail. Most skill engines say "do this"; APEX engines say "do this; here's a real-world example of what happens when you don't."

```markdown
## ⛔ Hardcoded color in component
```tsx
// FAIL — breaks dark mode, breaks rebrand, breaks design system
<div style={{ background: '#3b82f6' }}>
```
Why it fails: theme-swap doesn't reach inline styles. Bypasses the token contract from `03_PALETTE`. Found in 90% of "I added dark mode and it broke" tickets.

Fix: `style={{ background: 'var(--color-brand-primary)' }}` — references token.
```

### 11. Stack Lock File (`nexus.lock.yaml`) — NEW
A project-level pinned-stack file at the consumer's project root. Engines read it before recommending; recommendations that conflict with the lock are rejected. Prevents "the engine wants Drizzle but we use Prisma" friction.

```yaml
# nexus.lock.yaml — committed at project root
nexus-version: 4.0.0
stack:
  framework: next@15
  language: typescript@5.6
  database: postgres@16
  orm: prisma@5
  styling: tailwind@4
  state-server: tanstack-query@5
  state-client: zustand@5
  payments: stripe
  email: resend
  hosting: vercel
overrides:
  # Project-specific deviations from APEX defaults
  no-rsc: false
  csp-strict: true
locked-at: 2026-05-05
```

### 12. Project Maturity Heat-Map — NEW
`00_CORE` scans the existing project, scores each layer 0–10 against that layer's maturity rubric (declared in each engine's `_genome.yaml`), and outputs a heat-map. The router prioritizes engines for the **weakest** layer first instead of asking the user where to start.

```
PROJECT MATURITY (auto-scanned)
┌─────────────────┬──────┬──────────────────────────────────┐
│ Layer           │Score │ Recommendation                    │
├─────────────────┼──────┼──────────────────────────────────┤
│ INTELLIGENCE    │ 4/10 │ Run 02_INSIGHT — no event taxonomy│
│ DESIGN-SYSTEM   │ 6/10 │ Upgrade 03_PALETTE — HSL, not OKLCH│
│ INTERFACE       │ 7/10 │ Run 08_A11Y — only 3/12 patterns │
│ ENGINE          │ 8/10 │ ✓ Solid                          │
│ HARDENING       │ 3/10 │ ⚠ CRITICAL — Run 15_SECURE first │
│ DELIVERY        │ 5/10 │ Run 20_OBSERVE — no SLOs defined │
│ GROWTH          │ 2/10 │ Run 21_SEO + 22_GEO              │
└─────────────────┴──────┴──────────────────────────────────┘

Suggested order: 15_SECURE → 22_GEO → 21_SEO → 02_INSIGHT → 20_OBSERVE
```

### 13. Reasoning Trace Format — NEW
Beyond simple provenance: every meaningful decision an engine makes outputs a structured reasoning trace showing alternatives considered and rejection reasons. Audit-grade.

```yaml
decision: "Use OKLCH as working color space"
rule: "perceptual uniformity for accessible scale generation"
src: ["Detailed_Info#M02.1", "oklch.com", "M2-color-spec"]
confidence: DEFINITIVE
alternatives-considered:
  - id: HSL
    rejected-because: "Non-uniform lightness — same L value looks different at different hues"
  - id: LAB
    rejected-because: "Out-of-gamut clipping; less browser support"
  - id: LCH
    rejected-because: "Older standard; OKLCH is the modern refinement"
applies-to: [tokens-color.json generation, gradient interpolation]
```

This format is emittable into `contracts/decisions.log.yaml` so the entire project's decision history is queryable.

### 14. ANTI-SLOP Doctrine (`0A_ANTISLOP` engine) — NEW (per user feedback)
A dedicated **preventive guardrail engine** that runs alongside every session. Different from `17_GOVERN` which is reactive debugging — ANTI-SLOP stops bad work from happening in the first place. Inspired by the AI agent quality movement: hooks, hard blocks, anti-mocking, per-agent isolation, standardization. Six pillars:

**Pillar 1 — Hooks (Husky-managed git hooks)**
- `pre-commit` → strictest lint + typecheck + format (no soft warnings, only errors)
- `pre-commit destructive-detector` → block commits that delete >50 lines unless explicitly tagged `[REFACTOR-OK]`
- `pre-push` → unit + integration tests must 100% pass; zero `.only`, zero `.skip`, zero TODO comments without ticket links
- `post-action` → every agent action appended to `.nexus-agent.log`

**Pillar 2 — Hard Blocks (commands the agent CAN NEVER run)**
```yaml
# 0A_ANTISLOP/contracts/hard-blocks.yaml — read by the runtime
forbidden:
  - cmd: "git push --force"
    reason: "Force-push destroys history. Use --force-with-lease only with human approval."
  - cmd: "rm -rf /"
  - cmd: "DROP TABLE * IN production"
  - cmd: "DROP DATABASE"
  - cmd: "git reset --hard origin/main"
    reason: "Loses uncommitted work."
  - pattern: "AWS_SECRET|STRIPE_LIVE|.env.production"
    type: read-prevent
    reason: "Production secrets MUST never leave the vault."
require-confirmation:
  - "git rebase -i"
  - "DELETE FROM <table>"  # in any environment
  - "alter table"            # destructive schema changes
  - "rm -rf <dir>"
```

**Pillar 3 — Anti-Mocking Doctrine ("Never mock what you can use for real")**
| Pattern | Status | Replacement |
|---|---|---|
| `jest.mock('stripe')` | ⛔ blocked | Use Stripe test mode keys |
| `jest.mock('next/navigation')` | ⛔ blocked | Use real Playwright navigation |
| `jest.mock('@supabase/supabase-js')` | ⛔ blocked | Use Supabase local CLI (`supabase start`) |
| `jest.mock('postgres')` | ⛔ blocked | Use postgres in docker-compose |
| `jest.mock('redis')` | ⛔ blocked | Use redis in docker-compose |
| Mocking pure utility (e.g. `formatDate`) | ⛔ blocked | Don't mock — call the real fn |
| Mocking AI providers (OpenAI/Anthropic) | ▤ allowed | Use VCR-style fixtures or AI proxy |
| Mocking external HTTP that has no test env | ▤ allowed | Use MSW (Mock Service Worker) |

**Pillar 4 — Per-Agent Isolation**
When running multi-agent or sub-agent flows, every agent runs in its own git worktree:
```bash
# 0A_ANTISLOP/templates/isolate-agent.sh
git worktree add -b agent/<task-id>-<timestamp> ../worktrees/<task-id> main
cd ../worktrees/<task-id>
# agent works here, isolated from main
# on completion, merge back via PR — never direct
```
"An isolated agent is a safe agent."

**Pillar 5 — Standardization Manifest** (`nexus.standards.yaml` at project root)
Declares the answers to "where does X live?" so agents never invent new locations:
```yaml
issues-tracked-in: github-issues
learnings-stored-in: docs/learnings/
agents-work-in: ./worktrees/<task-id>/
work-reviewed-by: human-pr-review (CODEOWNERS-driven)
decisions-logged-in: contracts/decisions.log.yaml
session-logs-in: .nexus-session.log
gates-defined-in: 0A_ANTISLOP/contracts/gates.yaml
```

**Pillar 6 — Strictest Possible Quality Gates**
- ESLint: `--max-warnings=0` (treat warnings as errors)
- TypeScript: `strict: true`, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`, `noImplicitAny`, `noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns`, `noFallthroughCasesInSwitch`
- Prettier: zero diff after format
- Vitest/Jest: `--passWithNoTests=false`, fail on `.only`, fail on `.skip`
- Coverage: minimum 80% on changed files (CI gate)
- Bundle size: hard fail if >5% regression

The `0A_ANTISLOP` engine emits `contracts/hard-blocks.yaml` + `contracts/standards.yaml` + `contracts/anti-mocking.yaml` + `contracts/hooks/*.sh` (Husky scripts ready to install).

### 15. HERMES Self-Improvement Loop (`0H_HERMES` engine) — PRECISION SPEC (per user feedback)
The **engines learn from their own track record** — but with surgical precision. Every proposed change is shown as an explicit unified diff; user approves or rejects each one individually; full audit trail on every applied edit. This is the truly first-in-history piece, and the precision is what makes it safe.

**Elicitation-method library (BMAD Layer 2-derived enhancement):** before HERMES surfaces a proposal, it routes the candidate through one of 5 elicitation methods (`0H_HERMES/resources/elicitation-methods.md`) to deepen the analysis: (1) Reverse Brainstorm — what would make this proposal WORSE? (2) Five Whys — why does this pattern keep failing? (3) Inversion — what's the opposite recommendation, and is it ever valid? (4) Bounding — what's the smallest/largest scope where this applies? (5) Pre-Mortem — assume this proposal is applied and fails — what likely went wrong? Methods are auto-selected by proposal type. Reduces low-value Tier-E noise reaching the user.

**Halt-before-approval rule (STEP-04, BMAD Layer 2-derived):** every proposal that requires user approval must explicitly HALT in the audit log with `status: pending-user-approval` and a wait timestamp. No silent auto-advancement. The next session-start hook is the ONLY way pending proposals re-surface.

#### 15.1 — What HERMES IS allowed to touch

HERMES has explicit, narrow edit boundaries. It can ONLY propose changes to these files:

| File pattern | Permission | Reason |
|---|---|---|
| `*/resources/failure-modes.md` | ▤ propose-only | Append new symptom→cause→fix entries |
| `*/resources/anti-patterns.md` | ▤ propose-only | Append new concrete bad-example entries |
| `00_CORE/resources/routing-matrix.md` | ▤ propose-only | Refine intent→engine mappings |
| `*/_genome.yaml` confidence-tier annotations | ▤ propose-only | DEFINITIVE↔RECOMMENDED↔EXPERIMENTAL only |
| `*/_genome.yaml` maturity-rubric scoring weights | ▤ propose-only | Recalibrate scoring |
| `0H_HERMES/contracts/calibration.json` | ✓ direct-write | Running stats (HERMES owns this) |
| `0H_HERMES/contracts/feedback-events.jsonl` | ✓ append-only | Event stream (HERMES owns this) |

#### 15.2 — What HERMES CAN NEVER touch

| File pattern | Reason |
|---|---|
| `*/SKILL.md` | Core doctrine — only humans edit |
| `*/_genome.yaml` structure (inputs/outputs/exports) | Engine identity — humans only |
| `*/contracts/*.schema.json` | Schemas — humans only |
| `*/contracts/_schema.json` | Master schema — humans only |
| `0A_ANTISLOP/contracts/hard-blocks.yaml` | Security — humans only |
| `*/templates/*` | Templates — humans only |
| Any file outside `NEXUS_v4_APEX/` | Out of scope |
| Anything that DELETES content | HERMES is append-only / amend-only, never delete |

#### 15.3 — The 8-step HERMES proposal lifecycle

```mermaid
flowchart TD
    S1[1. DETECT - reconcile predicted vs actual from session log] --> S2
    S2[2. CLASSIFY - which permitted file to propose change to] --> S3
    S3[3. DIFF - generate exact unified diff] --> S4
    S4[4. JUSTIFY - reasoning trace with src + confidence + alternatives] --> S5
    S5[5. QUEUE - append to improvement-proposals.yaml NOT applied] --> S6
    S6[6. NOTIFY - next session start CORE shows pending proposals to user] --> S7
    S7[7. APPROVE - user reviews each proposal individually y/n/modify] --> S8
    S8[8. APPLY + AUDIT - approved edits applied with full audit log entry] --> Done

    S7 -.reject.-> Reject[Logged as rejected with timestamp + optional reason]
    S7 -.modify.-> Modify[User edits the diff before applying]
```

#### 15.4 — Every proposal looks EXACTLY like this

```yaml
# 0H_HERMES/contracts/improvement-proposals.yaml entry
proposal-id: HRMS-2026-05-05-001
proposed-at: 2026-05-05T14:32:11Z
status: pending  # pending | approved | rejected | applied | superseded
type: append  # append | amend | recalibrate (NEVER: delete)
scope: minor  # NEW (BMM-derived) — minor | moderate | major
                #   minor    = ≤1 file, <20 lines, internal-only
                #   moderate = 2-3 files, schema/contract edge, partial scope
                #   major    = 4+ files, breaks downstream consumers, redirects feature
blocking: false  # NEW (BMM-derived) — when true, re-surfaces every session-start until resolved
                #                       used for critical-path issues (auth, data integrity, security)
target-file: 16_PERFORM/resources/failure-modes.md
source-evidence:
  sessions-observed: 7
  sessions:
    - sid-2026-04-29-a3f
    - sid-2026-05-01-bb2
    - sid-2026-05-03-c01
    # ...
  pattern: "LCP > 4s when video element present in hero, no preload tag"

reasoning-trace:
  decision: "Add new failure-mode entry for hero-video LCP regression"
  rule: "video without preload causes LCP miss in 7/7 cases"
  src: ["session-log#sid-...", "Detailed_Info#M09.1", "web.dev/lcp"]
  confidence: RECOMMENDED  # not yet DEFINITIVE — only 7 cases
  alternatives-considered:
    - id: "Update existing image-LCP entry"
      rejected-because: "Different element type (video), different fix (preload + poster)"

# NEW (BMM-derived): explicit OLD/NEW/Rationale for human-readable review
# This is what the user sees during `nexus hermes review` — the unified-diff is the precise
# machine-applicable form, the OLD/NEW/Rationale block is the human-readable summary
proposal-display:
  OLD: |
    ## Symptom: LCP > 4s on mobile [PERFORM]
    Likely causes (ranked):
    1. Image LCP element not preloaded
    2. Render-blocking JS in <head>
  NEW: |
    ## Symptom: LCP > 4s on mobile [PERFORM]
    Likely causes (ranked):
    1. Image LCP element not preloaded
    2. Render-blocking JS in <head>
    
    ## Symptom: LCP > 4s when hero contains <video> [PERFORM]
    [conf: RECOMMENDED] [src: HRMS-2026-05-05-001, observed in 7 sessions]
    Likely causes (ranked):
    1. Video element not preloaded — diagnose: DevTools > Performance > LCP element
    2. Poster image not optimized — diagnose: Lighthouse audit
    3. Autoplay forcing main-thread work — diagnose: long-task profile
  Rationale: |
    Observed in 7 distinct sessions across 3 projects with hero-video pattern.
    Existing image-LCP entry doesn't cover video-specific fixes (preload="metadata",
    poster preload via <link rel="preload">). Adding new section keeps existing
    image guidance intact while adding video-specific diagnostic + fix paths.
    Flagged RECOMMENDED (not DEFINITIVE) — promote to DEFINITIVE after 10+ matched cases.

unified-diff: |
  --- a/16_PERFORM/resources/failure-modes.md
  +++ b/16_PERFORM/resources/failure-modes.md
  @@ -42,6 +42,17 @@
   ## Symptom: LCP > 4s on mobile [PERFORM]
   Likely causes (ranked):
   ...
  +
  +## Symptom: LCP > 4s when hero contains <video> [PERFORM]
  +[conf: RECOMMENDED] [src: HRMS-2026-05-05-001, observed in 7 sessions]
  +Likely causes (ranked):
  +1. ▣ Video element not preloaded — diagnose: DevTools > Performance > LCP element
  +   Fix: <video preload="metadata" poster="..."> + <link rel="preload" as="video">
  +2. ▤ Poster image not optimized — diagnose: Lighthouse audit
  +   Fix: AVIF poster, dimensions matching final video
  +3. △ Autoplay forcing main-thread work — diagnose: long-task profile
  +   Fix: defer autoplay until after LCP fires (IntersectionObserver)

audit-on-apply:
  required-fields-on-approval:
    - approved-by: <user-identity>
    - approved-at: <timestamp>
    - approval-mode: manual | bulk-low-risk | weekly-digest
    - file-sha-before: <sha256>
    - file-sha-after: <sha256>
```

#### 15.4-bis — Approve / Edit / Skip menu (BMM-derived) replaces y/n/modify

When `nexus hermes review` shows a proposal, the user gets a 3-button menu (not binary y/n):

```
HRMS-2026-05-05-001 — failure-modes.md  [scope: minor]  [blocking: false]

[OLD/NEW/Rationale block shown above]

What would you like to do?
  [a] Approve  — apply unified-diff exactly as proposed
  [e] Edit     — open diff in $EDITOR; HERMES applies edited version + audits the diff
  [s] Skip     — defer to next review cycle (re-surfaces; not rejected)
  [r] Reject   — permanently reject with optional reason; HERMES records reason as a learned signal
  [d] Discuss  — branch to elicitation (innovation #15.0 elicitation-method library)

Your choice [a/e/s/r/d]:
```

**Mode selector** (`nexus.project.yaml` → `hermes.review-mode`):
- `incremental` (BMM-derived default) — review one proposal at a time, full context shown
- `batch` — bundle all pending proposals, review as a set, single approve-all/edit-each/skip-all decision
- `weekly-digest` — bundle a full week's proposals into one Sunday review

#### 15.4-ter — Critical-path / blocking proposals

Proposals tagged `blocking: true` re-surface at every `SessionStart` until resolved (Approved or Rejected — Skipped does NOT clear blocking). HERMES auto-tags as blocking when:
- Target file is in `*/contracts/*.schema.json` (proposal would change downstream consumer expectations)
- Target file is `0A_ANTISLOP/contracts/hard-blocks.yaml` (security primitive)
- Source-evidence shows ≥3 sessions with gate failures attributable to absence of this proposal
- User manually flags via `nexus hermes block HRMS-...`

Blocking proposals are listed first in any review session and cannot be batched-auto-approved.

#### 15.5 — Every applied edit creates an audit entry

```yaml
# 0H_HERMES/contracts/audit-log.jsonl (append-only, never edited)
{
  "audit-id": "AUD-2026-05-05-001",
  "applied-at": "2026-05-05T15:01:42Z",
  "proposal-id": "HRMS-2026-05-05-001",
  "approved-by": "user-identity-from-git-config",
  "approval-mode": "manual",
  "approval-context": "weekly-digest review",
  "target-file": "16_PERFORM/resources/failure-modes.md",
  "file-sha-before": "a3f8...",
  "file-sha-after": "b4c9...",
  "diff-applied": "<full unified diff verbatim>",
  "reverter": "Run: nexus hermes revert AUD-2026-05-05-001",
  "supersedes": null,
  "superseded-by": null
}
```

Every edit is **revertable in one command**: `nexus hermes revert AUD-2026-05-05-001` reverses the diff and adds a new audit entry referencing the reverted one.

#### 15.6 — When the user is shown proposals

Three modes (user picks per-project in `nexus.project.yaml`):

```yaml
hermes:
  approval-mode: per-session  # default — shown at next session start
  # OR: weekly-digest         # batch every Sunday
  # OR: on-demand             # only when user runs `nexus hermes review`
  bulk-approve-low-risk: false  # default false — even low-risk needs explicit y/n
  auto-revert-on-regression: true  # if applied edit causes gate fails, auto-revert
```

#### 15.7 — User commands for HERMES (the audit interface)

```bash
nexus hermes status              # how many pending, last digest
nexus hermes review              # interactive: show each proposal, y/n/modify/skip
nexus hermes review HRMS-...     # review specific proposal
nexus hermes accept HRMS-...     # approve and apply
nexus hermes reject HRMS-... -m "reason"
nexus hermes diff HRMS-...       # show unified diff only
nexus hermes audit-log           # full audit history
nexus hermes audit-log --file 16_PERFORM/resources/failure-modes.md
nexus hermes revert AUD-...      # one-command revert with audit
nexus hermes calibration         # current predicted-vs-actual stats per rule
nexus hermes pause               # stop HERMES from emitting new proposals
nexus hermes resume
```

#### 15.8 — What HERMES learns (signals → permitted edits)

| Signal | Permitted edit | Confidence-tier change |
|---|---|---|
| Decision-trace `predicted: budget-pass` but actual `budget-fail` ≥ 5x | Demote rule confidence | DEFINITIVE → RECOMMENDED |
| Same symptom unmatched in failure-modes.md ≥ 3x | Append new entry to `failure-modes.md` | RECOMMENDED initial |
| Symptom matched ≥ 10x same fix worked | Promote in `failure-modes.md` | RECOMMENDED → DEFINITIVE |
| User adds engine X after CORE picked only Y, ≥ 3x | Propose routing-matrix amendment | — |
| Same anti-pattern detected in user code ≥ 3 projects | Append example to `anti-patterns.md` | RECOMMENDED initial |
| Maturity rubric score consistently mismatches reality | Propose rubric weight recalibration | — |
| User overrides engine output ≥ 5x | Flag rule for review (does NOT auto-edit) | propose review-flag only |

**Hermes is conservative by design.** Threshold of 3–10 occurrences before any proposal. Confidence tiers move slowly. Promotions require evidence over time.

#### 15.9 — Proposal Effectiveness Tracking (BMM-derived: closes the learning loop)

A persistent question after applying any HERMES proposal: **did this change actually help?** Without a reward signal, HERMES proposes-and-forgets — and the same root cause can re-surface as a different proposal months later. Effectiveness tracking reconciles every applied proposal against the **next 5 sessions** that touch the same file or the same symptom-class.

**Artifact:** `0H_HERMES/contracts/effectiveness-tracker.yaml` (append-only when proposals applied; updated on each session reconcile).

```yaml
# 0H_HERMES/contracts/effectiveness-tracker.yaml
- proposal-id: HRMS-2026-05-05-001
  applied-at: 2026-05-05T15:01:42Z
  audit-id: AUD-2026-05-05-001
  target-file: 16_PERFORM/resources/failure-modes.md
  scope: minor
  symptom-class: "lcp.video.preload"          # taxonomy from 16_PERFORM/resources/symptoms.md
  reconciliation-window: 5                     # next 5 sessions that match
  reconciliations:
    - session-id: sid-2026-05-08-x1y
      symptom-occurred: true
      fix-from-proposal-applied: true
      gate-passed: true
      verdict: completed                       # completed | in-progress | not-addressed
    - session-id: sid-2026-05-12-z3a
      symptom-occurred: true
      fix-from-proposal-applied: true
      gate-passed: true
      verdict: completed
    # ... 3 more sessions ...
  final-verdict: completed                     # ✓ completed | ⏳ in-progress | ✗ not-addressed
  effectiveness-score: 1.0                     # 0.0 – 1.0 (= completed sessions / window size)
  promotion-eligible: true                     # if score ≥ 0.8 AND window completed → confidence promotion proposal queued
```

**Reconciliation flow** (runs at SessionEnd hook for any session that touches a file with active reconciliations):

```mermaid
graph LR
    SE[SessionEnd hook] --> Q{Did this session touch any file with active reconciliations?}
    Q -->|No| Skip[skip]
    Q -->|Yes| Match[For each match: did symptom occur, was the fix applied, did gate pass?]
    Match --> Record[Append session-record to effectiveness-tracker.yaml]
    Record --> Done{All N reconciliations complete?}
    Done -->|No| Wait[continue]
    Done -->|Yes| Score[Compute final-verdict + effectiveness-score]
    Score --> Decide{score ≥ 0.8?}
    Decide -->|Yes| Promote[Queue confidence-promotion proposal: RECOMMENDED → DEFINITIVE]
    Decide -->|No, score ≤ 0.3| Demote[Queue demotion or revert proposal]
    Decide -->|0.3 < score < 0.8| Hold[No action — keep tracking]
```

**Three verdicts** (per BMM retrospective semantics):
- ✓ **Completed** — symptom recurred and the proposal's fix was applied + gate passed (≥80% of reconciliation window)
- ⏳ **In-Progress** — symptom recurred but partial fix or partial gate-pass (30-80% of window)
- ✗ **Not-Addressed** — symptom recurred and the proposal's fix was NOT applied or did not work (<30% of window)

**Outcomes:**
- Score ≥ 0.8 + window complete → HERMES auto-queues a confidence-tier promotion proposal (e.g., RECOMMENDED → DEFINITIVE) for user approval
- Score ≤ 0.3 + window complete → HERMES auto-queues a **revert or refine** proposal: "applied edit AUD-... had effectiveness 0.2 across 5 sessions — propose revert"
- Score 0.3-0.8 → tracker stays open; window auto-extended to next 5 matched sessions

**CLI:**

```bash
nexus hermes effectiveness                    # all tracked proposals + verdicts
nexus hermes effectiveness HRMS-...           # detail for one proposal
nexus hermes effectiveness --window-open      # only those still gathering data
nexus hermes effectiveness --eligible         # ones eligible for promotion/demotion proposals
```

**Why this matters:** without reconciliation, HERMES is a **one-way ratchet** — it adds patterns but never validates them. With effectiveness tracking, applied proposals create their own follow-up evidence, and the confidence-tier system becomes self-correcting. This is the missing reward signal in the original `hermes-agent` reference repo.

### 16. Style Reference Pack — NEW (per user feedback)
A library of **known-good real-world rulebooks** that engines load as exemplars when producing project-specific output. Acts as concrete-output reference so even a weaker model produces APEX-quality deliverables.

**Reference pack folder:**
```
NEXUS_v4_APEX/
└── _style-reference/
    ├── README.md                            (how engines reference this)
    ├── ux-ui-rulebook.example.md            (Jade-style 10-laws + spacing + typography rulebook — derived from the user's ux_ui_rules.md)
    ├── tokens-color.example.css             (production OKLCH palette example)
    ├── tokens-type.example.css              (production fluid type example)
    ├── csp.example.txt                      (production CSP from a real-world hardened deploy)
    ├── lighthouse-budget.example.json
    ├── prd.example.md                       (a real shipped PRD)
    ├── pillar-cluster.example.md            (a real topical authority map)
    ├── llms-txt.example.txt
    ├── ai-crawler-allowlist.example.txt
    └── pre-delivery-checklist.example.md    (the kind of concrete checklist users want)
```

Each engine's SKILL.md references the relevant exemplar in its frontmatter:
```yaml
style-reference:
  - _style-reference/ux-ui-rulebook.example.md  # for 01_FORGE / 06_LAYOUT / 07_COMPONENTS
  - _style-reference/tokens-color.example.css   # for 03_PALETTE
```

When `00_CORE` plans a session, it preloads the relevant style references along with the engine. Output quality becomes **model-agnostic** — even GPT-3.5 produces APEX-quality output because the exemplar is right there in context.

**The user's `ux_ui_rules.md.resolved` file is the FIRST entry in this pack** — it's exactly the level of operational concreteness APEX engines should produce.

### 17. Engine Modularity / Plug-In Architecture — NEW (per user feedback)
After build, engines can be **installed, uninstalled, swapped, or extended** without rebuilding the system. Each engine declares its capability in a machine-readable descriptor; CORE resolves dependencies and handles missing engines gracefully.

**4-layer merge semantics (BMAD Layer 2-derived):** when resolving `nexus.installed.yaml`, CORE merges in this order: install-base (defaults shipped with NEXUS) → user-base (`~/.nexus/installed.user.yaml` — personal preferences across projects) → team-override (`nexus.installed.yaml` — committed project config) → user-override (`nexus.installed.user.yaml` — gitignored personal project tweaks). Merge rules: scalars override (latest wins), arrays append (engines list grows), keyed-arrays-of-tables replace by key. This aligns directly with #25 Engine Customization Layer's merge model.

#### 17.1 — Capability Descriptor (`_capability.yaml` per engine)

In addition to `_genome.yaml` (machine internals), every engine ships a human-friendly `_capability.yaml`:

```yaml
# 03_PALETTE/_capability.yaml
id: nexus-palette
display-name: "Color & Aesthetic Engine"
short-description: "OKLCH-first palette generation, harmony rules, shadows, gradients, cultural color audit"
long-description: |
  Generates production-ready color tokens in OKLCH working space.
  Builds 12-step scales, applies harmony rules (mono/analogous/complementary/triadic),
  enforces 60-30-10 ratio, builds 6-tier shadow elevation, designs OKLCH gradients
  without dead-zone artifacts, audits cultural color conflicts for international products.
covers-modules: [Detailed_Info#M02]
provides-capabilities:
  - color-token-generation
  - harmony-selection
  - shadow-elevation
  - gradient-design
  - cultural-conflict-audit
  - data-viz-palette-generation
required-by-default: true   # ships in default install
removable: true             # can be uninstalled
swappable-with: []          # alternative implementations (none yet)
removing-breaks:
  - 04_TYPE: "uses --color-text-primary token"
  - 07_COMPONENTS: "consumes contracts/tokens-color.json"
  - 05_MOTION: "consumes elevation tokens for shadow animations"
disable-cost: HIGH         # LOW | MEDIUM | HIGH | CRITICAL
status: stable             # experimental | beta | stable | deprecated
version: 4.0.0
maintainer: nexus-apex-core
```

#### 17.2 — Project Engine Manifest (`nexus.installed.yaml`)

Every project tracks which engines are active:

```yaml
# nexus.installed.yaml (project root)
nexus-version: 4.0.0
installed-engines:
  meta: [00_CORE, 0A_ANTISLOP, 0H_HERMES]   # always required
  intelligence: [01_FORGE, 02_INSIGHT]
  design-system: [03_PALETTE, 04_TYPE, 05_MOTION]
  interface: [06_LAYOUT, 07_COMPONENTS, 08_A11Y]
  engine: [09_BUILD, 10_API, 11_DATA]       # SYNC, AI, EVAL not installed
  hardening: [15_SECURE, 16_PERFORM, 17_GOVERN, 18_TEST]
  delivery: [19_SHIP, 20_OBSERVE]
  growth: [21_SEO, 22_GEO]
  operator: [90_MEMORY]                     # PORTFOLIO, FREELANCE, MOBILE not installed

disabled-reason:
  12_SYNC: "Project has no realtime requirement — declared in nexus.project.yaml"
  14_EVAL: "Pre-AI-feature stage — install when AI features added"
  93_MOBILE: "Web-only project"
```

#### 17.3 — User commands for engine management

```bash
# Discovery
nexus list                            # all installed engines + status
nexus list --available                # all 25 engines with descriptions
nexus describe 03_PALETTE             # full _capability.yaml + dependencies + status
nexus capabilities                    # what capabilities this project provides

# Add / Remove
nexus install 14_EVAL                 # adds to nexus.installed.yaml
nexus install 14_EVAL --reason "AI feature added"
nexus uninstall 12_SYNC               # checks dependents, asks for confirmation
nexus uninstall 12_SYNC --force       # skip dependent check (dangerous)
nexus swap 11_DATA --with 11_DATA_DRIZZLE  # swap implementation (when alts exist)

# Audit
nexus deps                            # show dependency graph (mermaid)
nexus deps 03_PALETTE                 # what would break if I removed this
nexus orphans                         # engines emitting contracts no one consumes
nexus missing                         # engines consumed but not installed
```

#### 17.4 — Graceful degradation on missing engines

When an engine consumes a contract that's not produced (because the producer engine is uninstalled), CORE provides three paths:

```yaml
# Configurable per project in nexus.project.yaml
on-missing-contract:
  default: warn            # warn | error | fallback | skip
  fallbacks:
    contracts/tokens-color.json: _style-reference/tokens-color.example.css   # use exemplar
    contracts/events.ts:         skip                                         # silently skip
    contracts/csp.txt:           error                                        # MUST have
```

This makes the engine system genuinely modular. You can run a stripped-down NEXUS APEX for a static portfolio (just FORGE + PALETTE + TYPE + LAYOUT + SEO) without errors from missing API/DATA/SECURE engines.

### 18. Project Memory (`nexus.project.yaml`) — NEW (per user feedback)
**The missing layer.** When you tell the engine "this is an e-commerce site, jade gold accent, Philosopher display font, Stripe + Supabase stack, marketplace business model, luxury audience" — those facts must be **persistent** across sessions and **read by every engine**.

This is *different* from `nexus.lock.yaml` (stack pinning) and `nexus.installed.yaml` (engine roster). It's the project's **long-term memory** of brand, audience, decisions, design tokens, gates passed.

**Critical Implementation Rules section (BMAD Layer 2-derived):** beyond `decisions:` (which logs choices made), `nexus.project.yaml` now ships a `critical-implementation-rules:` section. The philosophy is "**document what engines will MISS, not what they would infer from code**". This is auto-loaded by every engine on activation. Examples:

```yaml
critical-implementation-rules:
  typescript:
    - "Strict mode enabled — never use `any` without [DEFINITIVE-OK] annotation"
    - "Use `interface` for public APIs, `type` for unions/intersections"
  code-organization:
    - "Components in src/components/ with co-located .test.tsx"
    - "API calls use the apiClient singleton — NEVER fetch() directly"
  framework-specific:
    - "All async ops use the handleError wrapper for consistent error handling"
    - "Feature flags accessed via featureFlag() from @/lib/flags"
  patterns-to-avoid:
    - "Don't use Redux — Zustand is the chosen state lib"
    - "Don't introduce new global CSS — use Tailwind tokens or CSS Modules"
```

Focus on UNOBVIOUS things. Do NOT document standard practices ("use semicolons", "indent with 2 spaces" — those belong in `.editorconfig`/Prettier). The validator (#26) flags `critical-implementation-rules` entries that look like they could have been inferred from code.

#### 18.1 — File anatomy

```yaml
# nexus.project.yaml (project root, committed to git)
nexus-version: 4.0.0
project:
  name: "Jade Hospitainment"
  type: e-commerce          # saas | e-commerce | portfolio | dashboard | landing | content
  business-model: marketplace
  primary-goal: bookings    # convert | inform | retain | delight | showcase
  launch-stage: pre-launch  # pre-launch | beta | shipped | mature
  international: false      # toggles cultural-conflict audits in PALETTE

audience:
  primary-persona:
    name: "Affluent Travelers"
    demographics: "35-55, $200k+ household, urban"
    jtbd: "Help me feel I'm making a smart, premium booking decision"
    sophistication: high
    device-split: "60% mobile, 40% desktop"
  emotional-journey:
    arrival: trust + intrigue
    exploration: confidence
    decision: validation + desire
    post-conversion: belonging

brand:
  tone-adjectives: [confident, minimal, premium]
  anti-pattern: "loud, busy, bargain-feeling"
  differentiator: "Curtain-reveal splash + Philosopher serif establishes editorial luxury"
  reference-brands: [Aman Resorts, Le Labo]

design-tokens:                # populated by 03_PALETTE / 04_TYPE / 05_MOTION
  colors:
    background-primary: "oklch(0.20 0.01 240)"   # #25282C charcoal
    background-secondary: "oklch(0.25 0.04 160)" # #0B2C23 deep green
    accent-primary: "oklch(0.84 0.14 90)"        # #EFCD62 jade gold
    accent-muted: "oklch(0.62 0.10 75)"          # #AC8831
    text-primary: "hsla(0,0%,98%,0.8)"
    text-bright: "#FFFFFF"
  typography:
    display: Philosopher
    subhead: Manrope-bold
    body: Manrope-regular
    scale-ratio: 1.250        # major third
  spacing:
    base-grid: 4px
    intra-inter-ratio: 1:2.5
  motion:
    timing-default: 200ms
    easing-default: cubic-bezier(0.22, 1, 0.36, 1)

stack:
  framework: next@15
  database: postgres@16
  orm: prisma@5
  styling: tailwind@4
  payments: stripe
  email: resend
  hosting: vercel
  # full list pinned in nexus.lock.yaml

features-shipped:             # appended by FORGE on each completed feature
  - id: feat-001
    name: "Villa Listings Grid"
    shipped-at: 2026-04-15
    engines-used: [01_FORGE, 03_PALETTE, 06_LAYOUT, 07_COMPONENTS, 09_BUILD, 11_DATA]
  - id: feat-002
    name: "Booking Overlay"
    shipped-at: 2026-04-22

decisions:                    # decision log (appended by every engine)
  - id: 2026-04-10-001
    by: 01_FORGE
    chose: "Marketplace model over single-vendor"
    src: "FORGE evaluation phase 3"
    confidence: DEFINITIVE
  - id: 2026-04-10-002
    by: 03_PALETTE
    chose: "OKLCH working space"
    src: ["Detailed_Info#M02.1"]
    confidence: DEFINITIVE
  - id: 2026-04-12-003
    by: 09_BUILD
    chose: "Stripe Checkout over custom card form"
    src: "PCI compliance + faster ship"
    confidence: RECOMMENDED

gates-passed:                 # populated by `nexus gate --all`
  design-tokens-only: { passed-at: 2026-04-15T... }
  oklch-palette-validate: { passed-at: 2026-04-15T... }
  60-30-10-ratio: { passed-at: 2026-04-15T... }
  # ...

gates-failing:
  csp-no-unsafe-inline: { failing-since: 2026-04-20, reason: "Stripe.js requires nonce" }

maturity-snapshot:            # written by `score-maturity.mjs`
  scored-at: 2026-05-04
  intelligence: 8
  design-system: 9
  interface: 7
  engine: 6
  hardening: 4              # NEXT PRIORITY
  delivery: 5
  growth: 3

hermes-config:
  approval-mode: per-session
  bulk-approve-low-risk: false
  auto-revert-on-regression: true

last-session: sid-2026-05-04-c91
last-updated: 2026-05-05T14:32:11Z
```

#### 18.2 — Read/Write protocol

**Every engine on activation:**
1. Reads `nexus.project.yaml` first
2. Pulls relevant sections (e.g., `03_PALETTE` reads `brand` + `design-tokens.colors`)
3. Honors what's there (e.g., never overrides accent color once set)
4. Appends new decisions / shipped features / gates passed

**Every engine on completion:**
- Appends to `decisions:` log with provenance
- Updates `gates-passed:` / `gates-failing:`
- Updates relevant `design-tokens:` if it produced new ones (with reason)

**Conflict resolution:**
- If a value already exists in `nexus.project.yaml`, the engine **NEVER silently overwrites**. It either honors the existing value or flags a conflict via `0A_ANTISLOP`.
- `nexus project diff` shows pending changes before write
- `nexus project commit` writes (similar to git staging model)

#### 18.3 — Why this matters for E-Commerce (your example)

Without project memory, every session re-asks: "what's the brand color? what's the persona? which payment provider?"

With project memory, your e-commerce flow becomes:

```bash
# Day 1 — initial setup (FORGE writes nexus.project.yaml)
> "Build me an e-commerce site, luxury travel marketplace, jade gold accent, Philosopher display font"
[01_FORGE] writes nexus.project.yaml
[03_PALETTE] reads brand, generates OKLCH 12-step scales preserving #EFCD62
[04_TYPE] reads typography, generates fluid clamp scale with Philosopher
[06_LAYOUT] reads project.type=e-commerce, scaffolds catalog + cart layout

# Day 30 — adding a feature (engines REMEMBER everything)
> "Add a wishlist feature"
[00_CORE] reads nexus.project.yaml — already knows: marketplace, jade gold, Philosopher, Stripe, Postgres+Prisma, mobile-first
[01_FORGE] generates PRD using existing persona
[09_BUILD] scaffolds wishlist using established stack — no re-asking
[11_DATA] adds wishlist table to existing Prisma schema
[02_INSIGHT] adds wishlist_added event to existing event taxonomy
```

The project becomes **stateful**. The engines become **context-aware**. The user **never repeats themselves**.

#### 18.4 — `90_MEMORY` engine promotion

The v3 `11_MEMORY` engine moves from operator layer to a **first-class memory engine** that owns `nexus.project.yaml`. It becomes the canonical reader/writer; other engines go through it for safety.

```
OPERATOR_LAYER → moves 90_MEMORY into a new MEMORY layer (or stays in operator with elevated status)
```

This makes `90_MEMORY` the **18th innovation's home engine**. Every read/write of `nexus.project.yaml` goes through it, with automatic git diff tracking and conflict detection.

### 19. Caveman-Compressed Memory Logs — NEW (per user feedback + caveman repo)
**Source:** [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) — proven ~46% input reduction on memory files, ~75% output reduction with full technical accuracy.

**The directly-requested fix.** User said: *"Logs of the Memory project should store in Short."* This innovation applies caveman-style compression to every entry that NEXUS engines write to `nexus.project.yaml` and to the session-handoff stream.

#### 19.1 — Compression scope (what gets compressed)

| Artifact | Compression level | Backup kept |
| --- | --- | --- |
| `nexus.project.yaml` → `decisions:` log entries | `full` (caveman default) | `nexus.project.yaml.original` (before each migration) |
| `nexus.project.yaml` → `gates-passed:` / `gates-failing:` | `ultra` (one-line) | — |
| `90_MEMORY/.nexus/memory.db` FTS5 row text | `ultra` (one-line) | — |
| `session-handoff.md` (saved on `PreCompact` hook) | `lite` (drop filler, keep grammar) | `.original.md` for the latest |
| `0H_HERMES/audit/applied-edits.log.yaml` | `full` | — |
| **NOT compressed:** `brand`, `audience.persona`, `design-tokens`, `stack` (semantic data — humans read these often) | none | — |

#### 19.2 — Compression levels (adopted from caveman)

```
lite   → drops filler ("the", "a", "Sure!", "Let me..."), keeps grammar
full   → fragments OK, drops articles, telegraphic but readable
ultra  → max compression, abbreviate everything, ≤120 tokens / entry
```

#### 19.3 — Decision log entry: long form vs caveman-compressed

Long form (~210 tokens):
```yaml
- id: 2026-04-10-002
  by: 03_PALETTE
  chose: "OKLCH working space because perceptual uniformity is needed for accessible color scale generation"
  src: ["Detailed_Info#M02.1", "oklch.com"]
  confidence: DEFINITIVE
  alternatives-considered:
    - id: HSL
      rejected-because: "Non-uniform lightness — same L value looks different at different hues"
    - id: LAB
      rejected-because: "sRGB clipping issues at edges"
```

Caveman `full` (~95 tokens, 55% smaller):
```yaml
- id: 2026-04-10-002
  by: PALETTE
  chose: OKLCH
  why: "perceptual uniform → accessible scales"
  src: [M02.1, oklch.com]
  conf: D
  alts: [HSL: non-uniform-L, LAB: clip]
```

Caveman `ultra` (~45 tokens, 78% smaller):
```yaml
- {id: 2026-04-10-002, by: PALETTE, chose: OKLCH, conf: D, alts: [HSL,LAB]}
```

#### 19.4 — Glossary expansion (zero ambiguity loss)

The compression is **lossless to the engine** because every short token maps to a fixed expansion table:

```yaml
# 90_MEMORY/resources/caveman-glossary.yaml
engines:
  PALETTE: 03_PALETTE
  TYPE: 04_TYPE
  # ... all 25 engines
confidence:
  D: DEFINITIVE
  R: RECOMMENDED
  E: EXPERIMENTAL
rejection-reasons:
  non-uniform-L: "non-uniform lightness across hues"
  clip: "sRGB clipping at gamut edges"
  legacy: "older / less-supported standard"
sources:
  M01.1: "Detailed_Info.md § M01 §1.1"
  # ... all module references
```

Engines write compressed; `nexus project show --full` expands on read. Git diffs stay readable because the format is line-stable.

#### 19.5 — CLI

```bash
nexus compress nexus.project.yaml         # in-place compression of decisions log
nexus compress --level ultra session-handoff.md
nexus compress --restore nexus.project.yaml  # restore from .original backup
nexus stats compression                   # how much memory have we saved this project?
```

#### 19.6 — Token math (worked example)

A 6-month-old project with ~120 decisions, ~80 gate events, ~40 session handoffs:
- Long form: ~52,000 tokens → loaded into context every session start
- Caveman `full` average compression: ~46% → ~28,000 tokens
- Caveman `ultra` for gates+handoffs only: ~64% on those → savings ~9,000 tokens
- **Net: ~33,000 tokens recovered every session** for actual work

This compounds across all `00_CORE` Phase-1 reads.

### 20. Lifecycle Hooks (6-event system) — NEW (from claude-capsule-kit)
**Source:** [arpitnath/claude-capsule-kit](https://github.com/arpitnath/claude-capsule-kit) — proven hook architecture for SQLite-backed memory + ANTI-SLOP.

NEXUS adopts six lifecycle events. Each is a hook entry-point that engines (especially `0A_ANTISLOP` and `90_MEMORY`) can subscribe to.

| Hook | When it fires | Default behavior |
| --- | --- | --- |
| `SessionStart` | Beginning of every NEXUS session | `90_MEMORY` reads `nexus.project.yaml` + last-handoff. `00_CORE` builds maturity heat-map. `0H_HERMES` shows pending proposals. |
| `PreToolUse` | Before any read/write/run/edit by an engine | `0A_ANTISLOP` validates: hard-block check, path-traversal check, prompt-injection scan, contract schema check, scope-reduction detection |
| `PostToolUse` | After every successful tool action | `90_MEMORY` appends to FTS5 index + decision log. Caveman-compress the entry. |
| `PreCompact` | When `00_CORE` detects context window > 75% | `90_MEMORY` writes `session-handoff.md` (caveman-compressed) — preserves continuity for next session |
| `SessionEnd` | End of session (manual or auto) | `90_MEMORY` writes session summary. `0H_HERMES` runs reconciliation, queues proposals for next session. |
| `Stop` | After every assistant response (granular) | `0A_ANTISLOP` quality check: scope creep? aspirational language? unjustified mocks? |

#### 20.1 — Hook registration

```yaml
# 0A_ANTISLOP/contracts/hooks.yaml
hooks:
  SessionStart:
    - load-project-memory
    - load-installed-engines
    - validate-stack-lock
    - show-pending-hermes-proposals
  PreToolUse:
    - hard-block-check
    - path-traversal-check
    - prompt-injection-scan
    - contract-schema-validate
  PostToolUse:
    - append-to-memory-db
    - caveman-compress-entry
    - update-token-budget
  PreCompact:
    - write-handoff-doc
    - compress-handoff
  SessionEnd:
    - write-session-summary
    - hermes-reconcile
    - queue-proposals
  Stop:
    - quality-check-response
    - scope-creep-detect
    - aspirational-language-scan
```

#### 20.2 — Why this matters

Without lifecycle hooks, ANTI-SLOP and MEMORY have to be triggered manually. With hooks, **enforcement is automatic and impossible to bypass** — every tool action is gated; every session boundary is preserved.

### 21. Specialist Subagents Layer — NEW (from claude-capsule-kit + caveman + BMAD Layer 2)
**Sources:** CCK (18 read-only investigators) + caveman (cavecrew subagents emit ~60% fewer tokens than vanilla agents) + BMAD Layer 2 (4 review specialists with proven patterns) + BMAD Layer 2 doctrine ("real subagents diverge, single-LLM roleplay converges").

NEXUS engines can spawn read-only specialist subagents that investigate and report back, never modify code. Each subagent gets a fresh context, returns ≤1500 tokens, and feeds findings back into the parent engine's decision log.

**Diversity-of-thought doctrine (BMAD Layer 2-derived, lives in `0A_ANTISLOP/resources/subagent-doctrine.md`):**
> When multiple perspectives are needed (adversarial review + edge-case + structural review on the same artifact), ALWAYS spawn parallel real subagents. NEVER roleplay multiple reviewer perspectives in a single LLM call — single-LLM roleplay tends toward consensus and feels performative; real parallel subagents produce genuinely independent perspectives that disagree productively. This is the architectural reason for the four review subagents listed below being separate, not merged.

#### 21.1 — Subagent roster

| Subagent | Owner engine | When to spawn |
| --- | --- | --- |
| `error-detective` | `17_GOVERN` | RCA on any production error |
| `debugger` | `17_GOVERN` | Step-through with stack trace analysis |
| `code-reviewer` | `18_TEST` | Pre-commit review |
| `architecture-explorer` | `00_CORE` | Brownfield codebase orientation |
| `refactoring-specialist` | `09_BUILD` | Safe refactor planning |
| `security-engineer` | `15_SECURE` | Threat modeling |
| `database-navigator` | `11_DATA` | Schema exploration |
| `database-architect` | `11_DATA` | Schema design + indexing |
| `system-architect` | `00_CORE` | Scalability analysis |
| `devops-sre` | `19_SHIP` | Production-readiness |
| `product-dx-specialist` | `10_API` | API ergonomics review |
| `context-librarian` | `90_MEMORY` | Cross-session context retrieval |
| `context-manager` | `90_MEMORY` | Compaction + handoff prep |
| `session-summarizer` | `90_MEMORY` | End-of-session summary |
| `a11y-auditor` | `08_A11Y` | WCAG audit + axe runs |
| `cwv-auditor` | `16_PERFORM` | Lighthouse + CrUX analysis |
| `seo-auditor` | `21_SEO` | Crawl + index analysis |
| `geo-auditor` | `22_GEO` | AI crawler + citation analysis |
| **`adversarial-reviewer`** [NEW, BMAD-derived] | `0A_ANTISLOP` | Quality gate before phase complete; finds-what's-missing, MIN-10 issues |
| **`edge-case-hunter`** [NEW, BMAD-derived] | `0A_ANTISLOP` | Mechanical path-tracing on diff/file/function; orthogonal to adversarial; JSON output `{location, trigger_condition, guard_snippet, potential_consequence}` |
| **`editorial-prose-reviewer`** [NEW, BMAD-derived] | `0A_ANTISLOP` | Microsoft Writing Style Guide baseline; 3-column fix table (Original / Revised / Changes); preserves voice |
| **`editorial-structure-reviewer`** [NEW, BMAD-derived] | `0A_ANTISLOP` | Document structural editing; CUT/MERGE/MOVE/CONDENSE/QUESTION/PRESERVE recommendations; reduction estimate |
| **`reconstructor`** [NEW, BMAD-derived] | `0H_HERMES` | Round-trip validation for caveman compression (innovation #27); reconstructs source from compressed artifact ONLY |

#### 21.2 — Subagent contract

```yaml
# {engine}/_subagents/{name}.yaml
name: code-reviewer
owner-engine: 18_TEST
mode: read-only                  # never modifies files
context: fresh                   # no inherited conversation
model-tier: sonnet               # quality/balanced/budget
token-budget:
  input: 8000
  output: 1500                   # caveman-style ceiling
returns: structured-finding      # JSON, not prose
returns-schema: contracts/finding.schema.json
when-to-spawn:
  - intent: "review code"
  - hook: PreToolUse on commit
  - explicit: nexus subagent run code-reviewer
```

#### 21.3 — Caveman-style output rule

All subagent findings are formatted as one-liners in caveman `full` mode:

```
L42: bug: user null. Add guard.
L87: perf: query in loop, batch with Prisma.
L103: a11y: button missing label.
```

Hard ceiling: 1500 tokens per subagent invocation. ANTI-SLOP gate enforces.

### 22. Tree-sitter Code Graph (Self-understanding) — NEW (from code-review-graph)
**Source:** [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) — proven 8.2× average token reduction across 6 real repos; 100% recall on impact analysis.

NEXUS gains a built-in code graph at two levels:

#### 22.1 — Internal graph: NEXUS understanding NEXUS

`0G_GRAPH` (lightweight utility inside `00_CORE`, NOT a full engine) maintains a graph of:
- Engines (nodes) ↔ contracts they emit/consume (edges)
- Resources (`failure-modes.md`, `anti-patterns.md`, etc.) → glyphs/sections referenced
- Subagents → owner engines

This powers:
- **Engine modularity dependency check** (innovation #17) — "what breaks if I uninstall `04_TYPE`?"
- **Maturity heat-map enrichment** — "your weakest layer is hardening, but `15_SECURE` depends on `10_API` which is also weak — fix `10_API` first"
- **HERMES blast radius** — when HERMES proposes a change, show which engines/contracts are affected

#### 22.2 — User-project graph: NEXUS understanding the user's codebase

When NEXUS runs on an existing project (brownfield), `0G_GRAPH` parses with Tree-sitter:
- 23 languages supported (TS/JS/Python/Go/Rust/Java/PHP/Ruby/etc.)
- Functions, classes, imports, call sites, inheritance, test detection
- Stored in `.nexus/graph.db` (SQLite, alongside memory.db)
- Incremental updates < 2s via SHA-256 file hash diff

This powers:
- **Brownfield onboarding** — replaces GSD's `/gsd-map-codebase`
- **Blast radius for changes** — "if I edit `tokens-color.json`, what user components break?"
- **Minimal context retrieval** — `00_CORE` Phase 1 calls `get_minimal_context` (~100 tokens) before deciding what else to read
- **Hub & bridge detection** — surfaces user-side architectural chokepoints
- **Risk-scored review** — `18_TEST` subagent prioritizes by impact

#### 22.3 — Token math

Real benchmarks from code-review-graph repo:
| User repo | Naive read | Graph-pruned | Reduction |
| --- | --- | --- | --- |
| Express-style | 693 | 983 | 0.7× (overhead on tiny changes) |
| FastAPI-style | 4,944 | 614 | 8.1× |
| Flask-style | 44,751 | 4,252 | 9.1× |
| Gin-style | 21,972 | 1,153 | 16.4× |
| **Average** | — | — | **8.2×** |

Trade-off: graph context can exceed naive reads on trivial single-file edits. `00_CORE` decides per-task: if changeset is < 3 files in same module, skip graph; otherwise use it.

#### 22.4 — Files

```
00_CORE/
├── graph/
│   ├── _service.md                  (architecture of the graph utility)
│   ├── parser.ts                    (Tree-sitter wrapper)
│   ├── store.ts                     (SQLite graph store)
│   ├── query.ts                     (blast-radius + minimal-context queries)
│   ├── ignore.example               (.nexus-graph-ignore example)
│   └── languages.yaml               (23 supported langs)
```

Plus `nexus graph build`, `nexus graph status`, `nexus graph blast <file>`, `nexus graph minimal-context <intent>` CLI.

### 23. Verify-Work UAT Phase — NEW (from get-shit-done + BMAD checkpoint-preview)
**Sources:** [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) verification phase + BMAD Layer 2 `bmad-checkpoint-preview` (5-step concern-ordered review).

After every phase completes, `00_CORE` orchestration runs a **5-step concern-ordered manual review** before declaring done. This closes the gap between "code exists, tests pass" and "the feature works the way the user expected" — and replaces the file-ordered diff (which loses the thread on changesets >5 files) with a comprehension-ordered walkthrough.

#### 23.1 — The 5 steps (concern-ordered, not file-ordered)

```mermaid
graph LR
    Exec[Execute Phase] --> Auto[Automated Verification: tests pass, gates green]
    Auto --> S1[1. Orientation: 1-line intent + surface-area stats]
    S1 --> S2[2. Walkthrough: by CONCERN, not file. Each concern explains WHY this approach was chosen]
    S2 --> S3[3. Detail Pass: 2-5 highest-blast-radius spots tagged auth/schema/security/billing]
    S3 --> S4[4. Testing: 2-5 manual observations to build confidence no test suite provides]
    S4 --> S5[5. Wrap-Up: Approve / Edit / Skip / Rework / Discuss]
    S5 -->|Approve| Done[Phase complete, write VERIFICATION.md]
    S5 -->|Edit| Edit[User edits VERIFICATION.md inline before approving — captures user observations]
    S5 -->|Skip| Skip[Mark phase as 'verified-deferred'; HERMES queues blocking proposal to revisit]
    S5 -->|Rework| Diag[Spawn debug subagents to find root cause]
    S5 -->|Discuss| Convo[User can ask: 'run advanced elicitation on the error handling']
    Edit --> Done
    Diag --> Plan[Create verified fix plan]
    Plan --> Exec
    Convo --> S2
```

**5-button menu (BMM-derived):** the wrap-up uses the same 3-button-plus-extension pattern as HERMES innovation #15.4-bis — Approve [a] / Edit [e] / Skip [s] / Rework [r] / Discuss [d]. Skip is **not the same as Approve**: a skipped phase is recorded as `verified-deferred` and HERMES auto-queues a `blocking: true` proposal that will re-surface every SessionStart until the user resolves with Approve or Rework. This prevents accidental "moved on without verifying" failure mode that GSD warns against.

**Why CONCERN-ordered, not FILE-ordered (BMAD Layer 2 insight):** a raw diff presents changes in file order, which is almost never the order that builds understanding. A reviewer sees a helper function before knowing why it exists, sees a schema change before understanding what feature it supports. By organizing by cohesive concern (e.g., "input validation", "API contract"), the highest-level intent comes first, then supporting implementation. The reviewer never encounters a reference to something they haven't seen yet.

**Detail Pass risk tags:** `[auth]`, `[schema]`, `[billing]`, `[public-API]`, `[security]`, `[migration]`, `[external-integration]`. The 2-5 highest-blast-radius spots are sequenced by "how much breaks if this is wrong" — not a bug hunt (CI handles correctness), an activation of risk awareness.

**It's a conversation, not a report:** at any step, the user can branch out (e.g., "run advanced elicitation on the error handling" routes to HERMES innovation #15's elicitation library; "spawn adversarial-reviewer + edge-case-hunter on the auth flow" parallel-runs both subagents from #21).

#### 23.2 — Artifacts emitted

```
.nexus/phases/{phase-num}/
├── VERIFICATION.md          (user-facing: pass/fail per deliverable, with fix-plan refs)
├── UAT-questions.yaml       (auto-extracted testable questions)
└── fix-plans/               (if user reported failures)
    ├── 001-fix-login-with-special-chars.plan.md
    └── ...
```

#### 23.3 — Question extraction rules

```yaml
# 00_CORE/resources/uat-extraction.md (excerpt)
extract-question-when:
  - artifact-emitted: PRD acceptance criteria → "Can you {verb} {object}?"
  - artifact-emitted: API endpoint → "Does {endpoint} return {expected} when {input}?"
  - artifact-emitted: UI component → "Does {component} look right on mobile + desktop?"
  - artifact-emitted: form → "Can you submit valid input? Does invalid input show clear errors?"
  - artifact-emitted: authentication → "Can you log in / log out / reset password?"
```

#### 23.4 — Why this matters

Automated verification confirms code exists and types are right. UAT confirms **the user's mental model matches the system's behavior**. This is what GSD calls "the moment vibecoding goes from garbage to reliable".

`nexus verify-work {phase}` is the CLI; the agent walks the user through; failures auto-spawn debug subagents and create fix plans ready for `nexus execute-phase {phase}` re-run.

### 24. Backlog / Seeds / Threads — NEW (from get-shit-done + hermes-agent)
**Sources:** GSD `plant-seed` / `add-backlog` / `thread` + Hermes agent-curated memory with periodic nudges.

NEXUS engines and users both capture forward-looking ideas without disrupting current flow. Owned by `90_MEMORY`.

#### 24.1 — Three artifact types

| Artifact | Use case | Lifetime |
| --- | --- | --- |
| `seed` | Forward-looking idea with **trigger condition** ("when stripe webhook reliability becomes a concern, revisit") | Surfaces automatically when condition matches |
| `todo` | Quick capture, parking lot — "look at INP later" | Manual review |
| `thread` | Persistent cross-session knowledge thread (e.g., "ongoing checkout-flow discussion") | Persists until explicitly closed |

#### 24.2 — Files

```yaml
# nexus.project.yaml additions
seeds:
  - id: seed-2026-05-04-001
    by: user
    text: "When we hit 1k MRR, evaluate switching from Resend to a transactional ESP with deliverability dashboard"
    trigger: "metric.mrr >= 1000"
    surfaced-at: null
    status: dormant

  - id: seed-2026-05-04-002
    by: 0H_HERMES
    text: "PerformanceObserver pattern for INP (chose 200ms threshold) appeared 3x — promote to skill?"
    trigger: "decision.count.matching('perf.inp.threshold') >= 3"
    surfaced-at: 2026-05-12
    status: surfaced
    proposal-ref: hermes-prop-2026-05-12-007

todos:
  - {id: t-001, text: "Add favicon", added: 2026-05-04, status: open}

threads:
  - id: thread-checkout-flow
    title: "Checkout flow refinements"
    created: 2026-04-15
    status: open
    summary: "Multi-session conversation about reducing friction; current focus: passkey support"
    last-touched: 2026-05-04
    summary-source: 90_MEMORY/resources/thread-summary.md
```

#### 24.3 — Trigger evaluation

`0H_HERMES` evaluates seed triggers at `SessionStart` and after every `gate-passed` event. When a trigger fires, the seed surfaces as a HERMES proposal — user still approves per innovation #15 protocol.

#### 24.4 — CLI

```bash
nexus seed plant "..." --trigger "metric.users >= 100"
nexus seed list                 # all seeds + status
nexus seed surfaced             # seeds whose triggers fired
nexus todo add "..."
nexus todo list
nexus thread open <name>
nexus thread close <id>
nexus thread show <id>          # caveman-compressed summary
```

#### 24.5 — Hermes-style nudge

After 50 decisions logged for a project, `0H_HERMES` proactively suggests:
> "You've established 12 patterns repeatedly. Promote any to skills? [nexus hermes nudge]"

User can accept/decline per individual pattern. Each promoted pattern becomes a project-local skill referenced from `nexus.installed.yaml`.

### 25. Engine Customization Layer — NEW (BMAD Layer 2-derived)
**Source:** BMAD `bmad-customize` SKILL + 4-layer TOML override system.

After install, users can **customize any engine for their project without forking**. Each engine declares which fields are overridable in `customize.yaml`; users author sparse override files (only changed fields) under `nexus.custom/`. CORE merges 4 layers at engine-activation time.

#### 25.1 — Files

```
nexus.custom/                                   (project root, NEW)
├── 03_PALETTE.yaml                            (team override, committed to git)
├── 03_PALETTE.user.yaml                       (user override, gitignored)
├── 09_BUILD.yaml
├── 09_BUILD.user.yaml
└── ... (one pair per customized engine)
```

Each engine root gains a `customize.yaml` declaration:

```yaml
# 03_PALETTE/customize.yaml — declares overridable surface
overridable:
  scalars:
    - default-color-space        # OKLCH | LCH | LAB
    - elevation-tiers-count       # 6 default
  arrays-append:
    - persistent-facts            # team conventions (BMM-derived: see persistent-facts spec below)
    - cultural-color-blocklist    # add hostile colors per culture
  keyed-arrays:
    - id: harmony-rules           # replace specific rules by id
    - id: shadow-tier-defaults
locked:
  - oklch-only-doctrine          # NEVER overridable (DEFINITIVE)
  - tokens-color-schema-shape    # JSON-schema cannot be overridden

# Persistent facts (BMM Layer-2 derived) — pinned context loaded at engine activation
persistent-facts:
  - "Brand primary is jade #00C9A7 — use across all surfaces"
  - "file:_style-reference/ux-ui-rulebook.example.md"  # file: prefix auto-loads contents
  - "Never use pure red (#FF0000) — competitor brand"

# Lifecycle hook arrays (BMM Layer-2 derived) — extension points per engine
activation-steps-prepend:
  - "Read brand-tokens.yaml from project root if present"
  - "If <project>/design-system/exists, mirror its structure"
activation-steps-append:
  - "Emit token-coverage report to .nexus/audits/03_PALETTE-coverage.md"
on-complete:
  - "Notify 90_MEMORY of any new tokens minted (decision log entry)"
  - "If 8+ shades created, suggest user add CONTRAST CHECK in verify-work"
```

**Persistent-facts loading rules:**
- Entries prefixed `file:` resolve to file contents (max 2k tokens per entry; truncated with `...[truncated]` notice if longer)
- Plain-string entries are loaded verbatim as facts the engine treats as fixed context
- Loaded facts are scoped to the engine's runtime — they do NOT bleed into 00_CORE or other engines
- Facts are appended to engine's L2 instructions section at activation; respect L2 token budget (5k cap per innovation #7)

**Lifecycle hook execution order** (resolved by `00_CORE/lib/resolve-customization.mjs`):
1. `activation-steps-prepend` runs BEFORE the engine's normal activation steps
2. Engine's normal SKILL.md activation runs
3. `activation-steps-append` runs AFTER successful activation
4. Engine performs its work
5. `on-complete` runs only on successful completion (skipped on error or user abort)
6. All hook outputs are captured in `.nexus/phases/{phase-num}/customization-hooks.log` for HERMES reconciliation

**Hooks vs `0A_ANTISLOP` 6-lifecycle hooks:** these are **engine-local** and per-customization. The 6 ANTI-SLOP hooks (innovation #20) are **system-wide** (SessionStart/PreToolUse/etc.). Both fire; engine-local hooks run inside the system-wide hook envelope.

#### 25.2 — Sparse override example

```yaml
# nexus.custom/03_PALETTE.yaml (team — committed)
[engine]
default-color-space: LCH        # override scalar (default was OKLCH)

[arrays.persistent-facts]
- "Brand primary is jade #00C9A7 — referenced in 8 documents"
- "Never use pure red — competitor brand"

[keyed-arrays.harmony-rules]
- id: triadic
  weight: 0.3                   # downweight triadic for this brand
```

```yaml
# nexus.custom/03_PALETTE.user.yaml (user personal — gitignored)
[engine]
elevation-tiers-count: 8        # I prefer more elevation granularity
```

#### 25.3 — 4-layer merge order (resolved at engine activation)

```
1. Install-base:    NEXUS_v4_APEX/03_PALETTE/customize.yaml [defaults]
2. User-base:       ~/.nexus/03_PALETTE.user.yaml             [global personal]
3. Team-override:   nexus.custom/03_PALETTE.yaml              [project team]
4. User-override:   nexus.custom/03_PALETTE.user.yaml         [project personal]
```

**Merge rules:**
- Scalars: latest wins
- Arrays declared in `arrays-append`: concatenated in order (later layers append)
- Keyed-arrays declared in `keyed-arrays`: matching keys replace, new keys append
- Items declared in `locked`: NEVER overridable (validator #26 errors if present in any custom file)

#### 25.4 — CLI

```bash
nexus customize 03_PALETTE                    # interactive: discover overridable surface, write override
nexus customize 03_PALETTE --field default-color-space --value LCH
nexus customize list                           # all engines with active overrides
nexus customize show 03_PALETTE                # resolved config (4-layer merged)
nexus customize diff 03_PALETTE                # show what differs from defaults
nexus customize reset 03_PALETTE               # delete override files
```

#### 25.5 — Implementation

`00_CORE/lib/resolve-customization.mjs` is invoked by `00_CORE` at engine activation. Returns merged config to the engine's runtime. Cached per-session; invalidated when any `nexus.custom/*` file is written.

#### 25.6 — Why this matters

Without customization layer, project-specific tweaks force a fork — which breaks `nexus update` and locks the project to a frozen NEXUS version. With #25, teams stay on the latest NEXUS while keeping project-specific behavior. Sparse + 4-layer merge means overrides are tiny (often <10 lines) and easy to review.

### 26. Two-Pass Contract Validator — NEW (BMAD Layer 2-derived)
**Source:** BMAD `tools/skill-validator.md` (27-rule catalog) + `tools/validate-skills.js` (14 deterministic rules implemented).

A **two-pass validator** for engine contracts and structure, adapting the proven Agent Skills open-standard rule catalog to NEXUS contracts. Pass 1 is deterministic (fast, no LLM); pass 2 is inference-based (judgment-required rules). Severity-tiered reporting, JSON output, CI-friendly.

#### 26.1 — The 27-rule catalog (adapted to NEXUS)

| Group | Rules | Severity |
| --- | --- | --- |
| **CONTRACT** (basic structure) | CONTRACT-01..07: SKILL.md exists, has frontmatter `name`/`description`, name format (`[a-z0-9-]+`), name matches dir, description quality (states what + when), body content present | CRITICAL/HIGH/MEDIUM |
| **GENOME** (machine metadata, NEXUS-specific) | GENOME-01..03: `_genome.yaml` exists, has `inputs`/`outputs`/`exports`, schema-valid | CRITICAL/HIGH |
| **CAPABILITY** (human metadata, NEXUS-specific) | CAPABILITY-01..02: `_capability.yaml` exists, schema-valid | HIGH/MEDIUM |
| **PATH** (encapsulation, BMAD-derived) | PATH-01..05: internal references use relative paths, no `installed_path` variable, external refs use `{project-root}` or config vars, no intra-engine path variables, **PATH-05 no reaching into another engine's internal files** | CRITICAL/HIGH/MEDIUM |
| **STEP** (sub-workflow conventions) | STEP-01..10: filename format `step-NN-description.md`, has Goal section, references next, halt-before-menu, no forward-loading, no name/description in step frontmatter, count 2-10, **STEP-08 step-file naming exact match `step-NN-kebab-description.md`**, **STEP-09 just-in-time loading (a step file MUST NOT reference content of step N+1 or later)**, **STEP-10 `stepsCompleted` frontmatter array required for any engine workflow with ≥3 steps (resumability)** | HIGH/MEDIUM/LOW |
| **SEQ** (sequential execution) | SEQ-01..02: no skip-step instructions (negation OK), no time estimates | HIGH/LOW |
| **REF** (reference integrity) | REF-01..03: variable references defined, file references resolve, **REF-03 invocation language uses "invoke"** not "read"/"follow"/"execute" | HIGH |

Total: **30 rules** (was 27; +3 from BMM round-2 audit). NEXUS-specific additions over BMAD: GENOME-01..03, CAPABILITY-01..02 (because NEXUS engines carry more metadata than the open-standard skill spec), and STEP-10 `stepsCompleted` (because NEXUS supports resumable multi-session workflows where BMAD assumed session-bound).

**Step-file architecture spec** (governs any engine that has ≥3-step workflow under `*/steps/`):

```yaml
# Engine workflow frontmatter (e.g., 09_BUILD/steps/_meta.yaml)
workflow:
  name: rsc-migration
  total-steps: 6
  resumable: true                 # if true, requires stepsCompleted tracking
  stepsCompleted: []              # appended by 00_CORE on each step completion
                                  #   format: [{step: 1, completed-at: ISO8601, artifact: path}]
```

**Just-in-time loading enforcement (STEP-09):** the validator scans each `step-NN-*.md` file and grep-fails if it contains references to `step-(NN+1)-*` or later step files. Forward-loading defeats the token-efficiency goal of step-files (load only what's needed for the current step). Backward references are allowed (a later step CAN reference earlier steps). Validated in Pass 1 (deterministic regex).

**Resumability enforcement (STEP-10):** if a workflow declares `resumable: true`, each step's completion handler must append a `{step, completed-at, artifact}` entry to `stepsCompleted`. On resume, 00_CORE reads `stepsCompleted` and skips already-completed steps. Validated in Pass 2 (inference — checks that completion handler exists and writes the array).

#### 26.2 — Pass 1: Deterministic (no LLM, runs in CI)

```bash
node scripts/validate-contracts.mjs --json [path/to/engine]
```

Implements **16 deterministic rules** (was 14; +STEP-08 naming-exact and STEP-09 just-in-time forward-load detection are deterministic regex): CONTRACT-01..07, GENOME-01..03, CAPABILITY-01..02, PATH-02, STEP-01, STEP-06, STEP-07, **STEP-08, STEP-09**, SEQ-02. Outputs JSON report. Exit code 1 on HIGH+ findings if `--strict`. Pass 1 still runs in <2s on full codebase (regex-only, no LLM).

#### 26.3 — Pass 2: Inference (LLM, on-demand)

```bash
nexus validate <engine|all> --inference
```

Implements **14 inference-based rules** (was 13; +STEP-10 `stepsCompleted` handler-exists check requires understanding the engine's completion logic) requiring judgment: PATH-01, PATH-03, PATH-04, PATH-05, WF-03, STEP-02, STEP-03, STEP-04, STEP-05, **STEP-10**, SEQ-01, REF-01, REF-02, REF-03. Skips rules that already passed Pass 1.

#### 26.4 — Output schema

```json
{
  "engine": "03_PALETTE",
  "files-scanned": 12,
  "summary": { "CRITICAL": 0, "HIGH": 1, "MEDIUM": 3, "LOW": 0 },
  "findings": [
    {
      "rule": "PATH-05",
      "severity": "HIGH",
      "file": "03_PALETTE/SKILL.md",
      "line": 87,
      "detail": "References ../04_TYPE/templates/font-pairing.md (reaches into another engine's templates)",
      "fix": "Use 'engine:04_TYPE' invocation, or extract shared resource to _style-reference/"
    }
  ],
  "passed-rules": ["CONTRACT-01", "CONTRACT-02", "..."]
}
```

#### 26.5 — CI integration

```yaml
# .github/workflows/nexus-validate.yml
- run: node scripts/validate-contracts.mjs --strict --json > validator-report.json
- run: cat validator-report.json | jq '.findings | length'  # exit 1 if HIGH+ issues
```

#### 26.6 — Why this matters

Without a validator catalog, contract drift accumulates silently — engine A starts emitting a field engine B never expected, and the chain breaks at runtime. The catalog catches this **before merge**, with deterministic pass running in <2s for the entire codebase. PATH-05 (encapsulation) prevents the brittle cross-engine coupling that makes refactoring impossible. REF-03 (invoke language) makes engine-as-unit boundaries crisp.

### 27. Lossless Compression Proof — NEW (BMAD Layer 2-derived)
**Source:** BMAD `bmad-distillator` Stage 4 round-trip validation.

Caveman compression (innovation #19) loses no information **by glossary design**. But that's a claim, not a proof. Innovation #27 adds an **optional `--validate` flag** that proves losslessness empirically: spawn a reconstructor subagent that has ONLY the compressed artifact (zero access to originals), reconstruct the source documents, then perform semantic diff against the actual originals. Report gaps (info missing from reconstruction) and hallucinations (info added that wasn't in source). Use for high-stakes compressed artifacts; skip for routine session logs (cost ~1500 tk per validation).

#### 27.1 — Flow

```mermaid
graph LR
    Comp[nexus compress doc.md --validate] --> Compressed[doc.compressed.md created]
    Compressed --> Spawn[Spawn reconstructor subagent]
    Spawn --> Recon[Reconstructor receives ONLY doc.compressed.md - zero access to original]
    Recon --> Reconstructed[doc.reconstructed.md - tmp file]
    Reconstructed --> Diff[Semantic diff: original vs reconstructed]
    Diff --> Report[doc.validation-report.md: PASS / PASS_WITH_WARNINGS / FAIL]
    Report --> Cleanup[Delete temp reconstructed file]
```

#### 27.2 — Validation report format

```yaml
---
type: nexus-compression-validation
compressed-artifact: docs/architecture.compressed.md
sources: [docs/architecture.md, docs/decisions.md]
created: 2026-05-05T18:42:11Z
---

## Validation Summary
- Status: PASS_WITH_WARNINGS
- Information preserved: ~96%
- Gaps found: 2
- Hallucinations detected: 0

## Gaps (info in originals but missing from reconstruction)
- "JWT 15min/7d split rationale" — Source: docs/decisions.md, Section: ADR-007
- "Stripe webhook idempotency key requirement" — Source: docs/architecture.md, Section: Payments

## Hallucinations (info in reconstruction not traceable to originals)
(none)

## Recommended Action
- Run targeted fix-pass: `nexus compress docs/architecture.md --fix-gaps`
- Or accept warnings if gaps are acceptable
```

#### 27.3 — Fix-pass loop

If gaps found, user can run a targeted fix-pass — adding the missing information without full recompression. Limit: **2 fix passes maximum** (per BMAD distillator pattern). After 2 passes, if gaps remain, validation FAILs and recommends manual intervention.

#### 27.4 — When to use

| Use case | Recommendation |
| --- | --- |
| Critical architecture docs | ALWAYS `--validate` |
| Decision logs / ADRs | ALWAYS `--validate` |
| PRD / architecture / API contracts | RECOMMENDED `--validate` |
| Routine session logs (`session-handoff.md`) | NEVER (overkill, glossary-passthrough is enough) |
| Caveman level=tribal output (~85% reduction) | RECOMMENDED `--validate` (more aggressive compression = more drift risk) |
| Caveman level=full output (~46% reduction) | OPTIONAL |

#### 27.5 — CLI

```bash
nexus compress docs/architecture.md --validate              # validates after compress
nexus compress docs/ --validate                              # validates folder of compressed files
nexus compress docs/architecture.md --fix-gaps               # targeted fix on validation gaps (max 2 passes)
nexus compress show-validation docs/architecture.md          # last validation report
```

#### 27.6 — Why this matters

Caveman's glossary-passthrough fallback (R9) is a **structural** lossless guarantee — the compressed file CAN be expanded losslessly because every glyph maps to its original phrase. But that doesn't catch *semantic* drift in the compressor itself. Round-trip validation proves the compressor preserved meaning, not just bytes. For `nexus.project.yaml` snapshots and ADR archives, that's worth ~1500 tk per validation.

## File Structure (full — every engine carries this footprint)

```
NEXUS_v4_APEX/
├── README.md                                  (entry, claims, version, install)
├── APEX_BLUEPRINT.md                          (this plan, polished)
├── CONVENTIONS.md                             (glyphs, tiering, contracts, modes)
├── CHANGELOG.md                               (per-engine semver tracking)
├── nexus.lock.yaml.example                    (stack-lock template — innovation #11)
├── nexus.project.yaml.example                 (project-memory template — innovation #18, w/ critical-implementation-rules)
├── nexus.standards.yaml.example               (standards manifest — innovation #14)
├── nexus.installed.yaml.example               (engine roster — innovation #17, 4-layer merge)
├── nexus.installed.user.yaml.example          (user-personal engine tweaks — gitignored — #17)
├── nexus.custom/                              (NEW — innovation #25 per-engine override layer)
│   └── README.md                              (how overrides work, 4-layer merge order)
│
├── _style-reference/                          (innovation #16 — exemplar pack)
│   ├── README.md                              (how engines reference exemplars)
│   ├── ux-ui-rulebook.example.md              (Jade-style applied rulebook)
│   ├── tokens-color.example.css
│   ├── tokens-type.example.css
│   ├── csp.example.txt
│   ├── lighthouse-budget.example.json
│   ├── prd.example.md
│   ├── pillar-cluster.example.md
│   ├── llms-txt.example.txt
│   ├── ai-crawler-allowlist.example.txt
│   └── pre-delivery-checklist.example.md
│
├── 00_CORE/                                   (the orchestration brain)
│   ├── SKILL.md                               (router · ~480 tk pro mode)
│   ├── _genome.yaml                           (CORE's own metadata)
│   ├── contracts/
│   │   ├── _schema.json                       (master JSON-schema for ALL contracts)
│   │   ├── session-manifest.schema.json       (output of orchestration plan)
│   │   ├── decision-trace.schema.json         (reasoning-trace format)
│   │   └── README.md                          (contract authoring guide)
│   ├── resources/
│   │   ├── routing-matrix.md                  (intent → engine selection table)
│   │   ├── complexity-scoring.md              (FCI/BFRI/MFRI math)
│   │   ├── maturity-rubric.md                 (0-10 scoring per layer)
│   │   ├── mode-selection.md                  (lite/pro/apex auto-pick logic)
│   │   ├── failure-modes.md                   (orchestration failure runbook)
│   │   └── anti-patterns.md                   (orchestration anti-patterns)
│   ├── templates/
│   │   ├── session-manifest.template.md
│   │   ├── decision-trace.template.yaml
│   │   └── nexus-lock.template.yaml
│   └── tests/
│       └── _validate.test.ts                  (engine self-test)
│
├── 0A_ANTISLOP/                               (preventive guardrail engine — innovation #14)
│   ├── SKILL.md
│   ├── _genome.yaml
│   ├── _capability.yaml                       (innovation #17)
│   ├── customize.yaml                         (NEW — innovation #25 overridable surface declaration)
│   ├── contracts/
│   │   ├── hard-blocks.yaml                   (forbidden commands + patterns)
│   │   ├── standards.yaml                     (issues/learnings/work/review locations)
│   │   ├── anti-mocking.yaml                  (what must use real tools, not mocks)
│   │   ├── gates.yaml                         (zero-tolerance gate definitions)
│   │   └── hooks/                             (Husky scripts ready to install)
│   │       ├── pre-commit.sh
│   │       ├── pre-push.sh
│   │       ├── commit-msg.sh
│   │       └── post-action.sh
│   ├── resources/
│   │   ├── hard-block-doctrine.md
│   │   ├── anti-mocking-philosophy.md
│   │   ├── per-agent-isolation.md             (worktrees + sandboxes pattern)
│   │   ├── strictest-lint-config.md
│   │   ├── strictest-tsconfig.md
│   │   ├── agent-logging-protocol.md
│   │   ├── subagent-doctrine.md               (NEW — diversity-of-thought rule, BMAD Layer 2-derived)
│   │   ├── failure-modes.md
│   │   └── anti-patterns.md                   (slop-pattern catalog)
│   ├── templates/
│   │   ├── husky-init.sh
│   │   ├── isolate-agent.sh
│   │   ├── nexus-standards.template.yaml
│   │   ├── eslint.strictest.template.json
│   │   ├── tsconfig.strictest.template.json
│   │   └── docker-compose.test-real.template.yml
│   ├── _subagents/                            (NEW — 4 review subagents, BMAD Layer 2-derived, innovation #21)
│   │   ├── adversarial-reviewer.md            (10-issue minimum, finds-what's-missing)
│   │   ├── adversarial-reviewer.contract.yaml (token budget 1500, output schema)
│   │   ├── edge-case-hunter.md                (mechanical path-tracing)
│   │   ├── edge-case-hunter.contract.yaml     (JSON output: location/trigger/guard/consequence)
│   │   ├── editorial-prose-reviewer.md        (Microsoft Style Guide, 3-column fix table)
│   │   ├── editorial-prose-reviewer.contract.yaml
│   │   ├── editorial-structure-reviewer.md    (CUT/MERGE/MOVE/CONDENSE/QUESTION/PRESERVE)
│   │   └── editorial-structure-reviewer.contract.yaml
│   └── tests/
│       └── _validate.test.ts
│
├── 0P_PLUGINS/                                (Bucket-A plugin adapter — META utility)
│   ├── SKILL.md                               (~200 tokens — thin adapter doc)
│   ├── _genome.yaml
│   ├── contracts/
│   │   ├── plugin-registry.schema.json
│   │   └── plugin-health.schema.json
│   ├── resources/
│   │   ├── adapter-protocol.md                (how adapters translate plugin JSON → NEXUS contracts)
│   │   ├── native-fallback-policy.md          (when to fall back, what's lost in lite mode)
│   │   ├── failure-modes.md
│   │   └── anti-patterns.md
│   ├── templates/
│   │   ├── plugin-registry.template.yaml
│   │   ├── caveman-adapter.template.mjs
│   │   ├── cgr-adapter.template.mjs
│   │   ├── cck-adapter.template.mjs
│   │   ├── caveman-native-lite.template.mjs
│   │   ├── cgr-native-lite.template.mjs
│   │   └── cck-native-lite.template.mjs
│   ├── lib/
│   │   ├── health.mjs                         (runs at session start)
│   │   ├── version-pin.mjs
│   │   └── adapter-loader.mjs
│   └── tests/
│       └── _validate.test.ts
│
├── 0H_HERMES/                                 (self-improvement loop — innovation #15)
│   ├── SKILL.md
│   ├── _genome.yaml
│   ├── contracts/
│   │   ├── feedback-events.schema.json        (typed feedback event format)
│   │   ├── improvement-proposals.schema.json
│   │   ├── calibration.schema.json
│   │   └── weekly-digest.template.md
│   ├── resources/
│   │   ├── feedback-loop-architecture.md
│   │   ├── reconciliation-doctrine.md         (predicted vs actual)
│   │   ├── pattern-detection.md
│   │   ├── confidence-recalibration.md
│   │   ├── auto-amend-rules.md                (when to update failure-modes/anti-patterns)
│   │   ├── consent-boundary.md                (HERMES never auto-applies — always proposes)
│   │   ├── failure-modes.md
│   │   └── anti-patterns.md
│   ├── templates/
│   │   ├── feedback-event.template.json
│   │   ├── proposal.template.yaml
│   │   ├── calibration-report.template.md
│   │   └── weekly-digest.template.md
│   └── tests/
│       └── _validate.test.ts
│
├── 01_FORGE/                                  (pattern repeats for ALL 22 engines)
│   ├── SKILL.md
│   ├── _genome.yaml
│   ├── _capability.yaml                       (innovation #17)
│   ├── customize.yaml                         (NEW — innovation #25 overridable surface declaration; every engine ships this)
│   ├── contracts/
│   │   ├── prd.contract.md                    (PRD output schema)
│   │   ├── persona.contract.json              (typed persona schema)
│   │   ├── jtbd.contract.json                 (JTBD canvas schema)
│   │   └── ac.schema.json                     (acceptance-criteria JSON-schema)
│   ├── resources/
│   │   ├── jtbd-framework.md                  (deep-dive — Detailed_Info M01.1)
│   │   ├── ia-protocols.md                    (card sorting + tree testing)
│   │   ├── nav-decision-tree.md               (when to use which nav pattern)
│   │   ├── friction-calibration.md            (good vs bad friction)
│   │   ├── form-ux-doctrine.md                (multi-step, validation timing, smart defaults)
│   │   ├── progressive-disclosure.md          (decision table)
│   │   ├── content-hierarchy.md               (4-role protocol)
│   │   ├── failure-modes.md                   (PRD-stage failure runbook)
│   │   ├── anti-patterns.md                   (vague spec, missing AC, etc.)
│   │   └── claude-md-generator.md             (CLAUDE.md template generator)
│   ├── templates/
│   │   ├── prd.template.md
│   │   ├── persona.template.json
│   │   ├── jtbd-canvas.template.md
│   │   ├── claude-md.template.md
│   │   └── brand-brief.template.md
│   └── tests/
│       └── _validate.test.ts
│
├── 02_INSIGHT/  ... 22_GEO/                   (same shape — see breakdown below)
│
├── OPERATOR_LAYER/
│   ├── 90_MEMORY/                             (carried from v3, contracts added)
│   ├── 91_PORTFOLIO/
│   ├── 92_FREELANCE/
│   └── 93_MOBILE/                             (RN only — clearly marked NOT web)
│
├── scripts/
│   ├── audit-tokens.mjs                       (per-engine budget enforcement)
│   ├── nexus-gate.mjs                         (single-command unified gate)
│   ├── validate-contracts.mjs                 (innovation #26 Pass 1 — 14 deterministic rules, JSON output, --strict)
│   ├── validate-contracts-inference.mjs       (innovation #26 Pass 2 — 13 inference rules, on-demand)
│   ├── score-maturity.mjs                     (project maturity heat-map)
│   ├── plan-session.mjs                       (build session manifest)
│   ├── customize.mjs                          (NEW — innovation #25 interactive override authoring)
│   ├── round-trip-validate.mjs                (NEW — innovation #27 caveman compression validation)
│   ├── shard.mjs                              (NEW — BMAD Layer 2 markdown sharding)
│   ├── index.mjs                              (NEW — BMAD Layer 2 folder auto-indexing)
│   ├── compress.mjs                           (caveman compression via plugin or native lite)
│   ├── verify-work.mjs                        (innovation #23 5-step concern-ordered review)
│   ├── plugin-install.mjs · plugin-health.mjs · plugin-list.mjs (delegate to 0P_PLUGINS)
│   ├── hermes-reconcile.mjs · hermes-review.mjs · hermes-revert.mjs · hermes-audit-log.mjs
│   ├── seed.mjs · todo.mjs · thread.mjs       (innovation #24)
│   ├── subagent.mjs                           (run any specialist subagent)
│   └── lib/
│       ├── glyphs.mjs                         (canonical glyph constants)
│       ├── parse-genome.mjs                   (read _genome.yaml files)
│       ├── parse-capability.mjs               (read _capability.yaml files)
│       ├── parse-customize.mjs                (NEW — read customize.yaml declarations)
│       ├── resolve-customization.mjs          (NEW — innovation #25 4-layer merge)
│       ├── validator-rules.mjs                (NEW — innovation #26 27-rule catalog impl)
│       ├── contract-chain.mjs                 (build emit→consume DAG)
│       └── caveman.mjs                        (caveman adapter or native lite)
│
└── tests/
    ├── all-engines-have-genome.test.mjs
    ├── all-engines-have-capability.test.mjs
    ├── all-engines-have-customize.test.mjs    (NEW — innovation #25 every engine declares overridable surface)
    ├── contract-chain-no-orphans.test.mjs
    ├── token-budgets-respected.test.mjs
    ├── glyphs-consistent.test.mjs
    ├── validator-27-rules.test.mjs            (NEW — innovation #26 all 27 rules detect+fix correctly)
    ├── validator-pass1-deterministic.test.mjs (NEW — innovation #26 Pass 1 fast + no LLM)
    ├── path-encapsulation-no-cross-engine-reach.test.mjs (NEW — PATH-05 from innovation #26)
    ├── invoke-language-not-read-execute.test.mjs (NEW — REF-03 from innovation #26)
    ├── engine-overrides-merge.test.mjs        (NEW — innovation #25 4-layer merge correctness)
    ├── engine-overrides-locked-fields.test.mjs (NEW — innovation #25 locked fields error if overridden)
    ├── round-trip-validation.test.mjs         (NEW — innovation #27 fixture compress → reconstruct → diff)
    ├── round-trip-fix-pass-limit-2.test.mjs   (NEW — innovation #27 enforces max 2 fix passes)
    ├── adversarial-reviewer-min-10-issues.test.mjs (NEW — innovation #21 BMAD-derived subagent)
    ├── edge-case-hunter-json-schema.test.mjs  (NEW — innovation #21 BMAD-derived subagent)
    ├── editorial-prose-three-column-output.test.mjs (NEW — innovation #21 BMAD-derived subagent)
    ├── editorial-structure-recommendations.test.mjs (NEW — innovation #21 BMAD-derived subagent)
    ├── subagent-doctrine-no-roleplay.test.mjs (NEW — innovation #21 diversity-of-thought enforcement)
    ├── checkpoint-preview-concern-ordered.test.mjs (NEW — innovation #23 not file-ordered)
    ├── critical-implementation-rules-loaded.test.mjs (NEW — innovation #18 every engine loads project rules)
    ├── elicitation-method-library-applied.test.mjs (NEW — innovation #15 HERMES uses methods)
    ├── progressive-disclosure-l1-l2-l3.test.mjs (NEW — innovation #7 L1 ≤100 tk, L2 < 5k tk)
    ├── shard-doc-roundtrip.test.mjs           (NEW — BMAD Layer 2 split + reconcatenate)
    ├── index-folder-descriptions-3-10-words.test.mjs (NEW — BMAD Layer 2 description quality)
    └── no-bmad-layer1-shape.test.mjs          (R11 — grep for forbidden Layer-1 patterns: persona names, agent codes, "party mode", "nexus next", "NBB", "BMad Builder")
```

**Per-engine footprint:** SKILL.md + `_genome.yaml` (machine internals) + `_capability.yaml` (human-readable capability descriptor — innovation #17) + `customize.yaml` (overridable surface — innovation #25) + `contracts/` (2–4 files) + `resources/` (6–10 files including `failure-modes.md` + `anti-patterns.md`) + `templates/` (3–6 files) + optional `_subagents/` (when engine owns specialists) + `tests/_validate.test.ts`. Average **~16 files per engine × 25 engines = ~400 engine files** plus 4 operator engines (~30 files) plus scripts/tests (~25 files) = **~455 files total**.

---

## Orchestration Model — How `00_CORE` Actually Works

`00_CORE` is not a passive router. It's a multi-phase decision system. This was thin in v3 and is the heart of APEX.

### The 13-phase orchestration flow (with META + Memory + Verify-Work + Lifecycle Hooks)

```mermaid
flowchart TD
    UserMsg[User Request] --> P1
    P1[P1: Intent Classification] --> P2
    P2[P2: Read nexus.lock + nexus.installed + nexus.standards] --> P2b
    P2b[P2b: Read nexus.project.yaml via 90_MEMORY - PROJECT CONTEXT] --> P3
    P3[P3: HERMES Pending-Proposals Check show user any unreviewed] --> P4
    P4[P4: ANTI-SLOP Pre-flight Hard-Blocks Check] --> P4b{Hard blocks violated?}
    P4b -->|Yes| Halt[HALT - reject request with reason]
    P4b -->|No| P5
    P5[P5: Project Maturity Scan] --> P6
    P6[P6: Complexity Scoring FCI/BFRI/MFRI/CRI] --> P7
    P7[P7: Engine Selection - Mode Selection - check installed engines] --> P8
    P8[P8: Contract Chain Builder - graceful fallback for missing] --> P9
    P9[P9: Session Manifest Emission - user reviews] --> ExecLoop

    subgraph ExecLoop [Execution Loop]
        direction TB
        Run[Run Engine N at chosen mode reads project memory] --> AntiSlopWatch[ANTI-SLOP watches every action]
        AntiSlopWatch --> Validate[Validate Emitted Contract]
        Validate --> WriteMem[Engine appends to nexus.project.yaml via 90_MEMORY]
        WriteMem --> Next{More engines?}
        Next -->|Yes| Run
        Next -->|No| Gate
        Gate[npx nexus gate --all] --> P10
    end

    P10[P10: VerifyWork UAT - innovation #23 - user walks through deliverables] --> P11
    P11[P11: Session Log Append - caveman-compress to memory.db - innovation #19] --> P12
    P12[P12: PreCompact handoff if needed - hook from innovation #20] --> P13
    P13[P13: Hand to HERMES - non-blocking reconciliation + nudge check + seed-trigger eval] --> Hermes
    Hermes[HERMES queues proposals to improvement-proposals.yaml NOT auto-applied] --> Done[Session Complete - SessionEnd hook fires]
```

**The META engines book-end every session:**
- **P2b — `90_MEMORY`** loads project context (innovation #18) + memory.db FTS5 index (innovation #19)
- **P3 — `0H_HERMES`** shows pending proposals + surfaced seeds (innovation #24)
- **P4 — `0A_ANTISLOP`** blocks bad work before it starts via 6 lifecycle hooks (innovation #20: SessionStart hook fires here)
- **WriteMem inside loop — `90_MEMORY`** persists every decision via PostToolUse hook (caveman-compressed per innovation #19)
- **P10 — Verify-Work UAT (innovation #23)** — user manually confirms deliverables work as expected before session is marked complete
- **P11 — `0H_HERMES`** reconciles outcomes; runs nudge check (innovation #24)
- **All 6 lifecycle hooks fire automatically (innovation #20)**: SessionStart at top, PreToolUse before every action, PostToolUse after every action, PreCompact when context > 75%, SessionEnd at bottom, Stop after each assistant response

### What each phase does

**Phase 1 — Intent Classification** [src: M01 + v3 ORCHESTRATE Phase 0]
Classify the user's message into one of: `simple-fix` (skip orchestration entirely) · `vague-request` (route to FORGE) · `bug` (route to GOVERN) · `feature` (full pipeline) · `audit` (read-only review) · `migration` (use migration playbook).

**Phase 2 — Stack Lock Read**
If `nexus.lock.yaml` exists at project root, read it. Every engine recommendation downstream is constrained by this lock. If absent, FORGE will create one as part of its first run.

**Phase 3 — Project Maturity Scan**
Scan filesystem for evidence of each layer's presence. Score each layer 0–10 against the rubric in each engine's `_genome.yaml`. Outputs the heat-map (innovation #12).

**Phase 4 — Complexity Scoring**
Compute FCI / BFRI / MFRI from v3 plus a new APEX score: **CRI (Citation Readiness Index)** for content tasks. Each score determines the mode tier per engine.

**Phase 5 — Engine Selection + Mode Selection**
Use the routing matrix (`resources/routing-matrix.md`) to pick the minimum engine set. Use `mode-selection.md` to pick lite/pro/apex per engine based on complexity score and maturity gap.

**Phase 6 — Contract Chain Builder**
Read each selected engine's `_genome.yaml`, build a DAG of emit→consume relationships, topologically sort. Detect orphans (engine emits a contract no one consumes — warn) and missing producers (engine consumes a contract not emitted — abort).

**Phase 7 — Session Manifest Emission**
Output a single `.nexus-session.md` file showing:
- The user's request restated
- Maturity heat-map
- Selected engines (in order)
- Selected modes per engine
- Contract chain DAG (mermaid)
- Estimated token cost
- Quality gates that will run

User reviews → confirms → execution loop runs.

### Routing matrix (excerpt — full table in `00_CORE/resources/routing-matrix.md`)

| User signal | Intent class | Engines (min set) | Default modes |
|---|---|---|---|
| "Build me a landing page" | feature | FORGE→PALETTE→TYPE→LAYOUT→COMPONENTS→A11Y→MOTION→BUILD→PERFORM→SEO | pro |
| "My LCP is bad" | bug | GOVERN→PERFORM→OBSERVE | pro |
| "Audit our security" | audit | SECURE→GOVERN→TEST | apex |
| "Add user auth" | feature | FORGE→API→DATA→SECURE→BUILD→TEST | pro |
| "Improve color palette" | feature | PALETTE→A11Y→COMPONENTS | pro |
| "Why am I not in AI Overviews" | audit | GEO→SEO→CONTENT-AUDIT | apex |
| "Refactor this file" | simple-fix | (none — direct edit) | — |
| "Set up my new project" | feature | FORGE→ALL→OPERATOR(MEMORY) | pro |
| "Build with AI features" | feature | FORGE→AI→EVAL→API→DATA→OBSERVE | apex (AI) + pro (rest) |
| "Make it work offline" | feature | SYNC→DATA→PERFORM | pro |

## Per-engine SKILL.md Canonical Template

Every engine's `SKILL.md` follows this exact shape so the router can parse them uniformly and the user can grok any engine in 30 seconds:

```markdown
---
name: nexus-<engine>
description: "<paragraph elevator pitch including triggers · what this engine owns · who it pairs with>"
triggers: [<flat list of trigger words>]
layer: <intelligence|design-system|interface|engine|hardening|delivery|growth>
mode-default: pro
token-budget:
  lite: 150
  pro: 480
  apex: 900
  hard-cap: 1000
emits-contract: [contracts/<artifact-1>, contracts/<artifact-2>]
consumes-contract: [<upstream artifacts>]
pairs-with: [<engine ids>]
provenance-source: Detailed_Info#M<NN>
---

# NEXUS <ENGINE> v4.0
> [DEFINITIVE] One-line invariant law that defines this engine's purpose

## ▣ Phase Map  (glyph-compressed — no prose)
P-1 ▣ <Pre-flight: read upstream contracts> [src: M<NN>.x]
P0  ▣ <Initial decision: which sub-protocol> [src: ...]
P1  ▣ <Core protocol step 1>
P2  ▣ <Core protocol step 2>
...
PN  ▣ <Emit contract>

## ▣ Decisions  (table-only — no narrative)
| Signal | Decide | Confidence | Source |
|--------|--------|-----------:|--------|

## ▣ Code Patterns  (reference, not paste — full code in templates/)
@templates/<file>.template.<ext>

## ▣ Quality Gates Contributed
- gate-name-1 → <one-line definition>
- gate-name-2 → ...

## ▤ Resources  (load on demand — only when triggers fire)
| File | Load when |
| `resources/<topic>.md` | Trigger condition |

## ⛔ Traps
| Catch | Fix |

## ⊕ Reasoning Trace Format
This engine emits decisions in `contracts/decisions.log.yaml` using innovation #13 format.
```

---

## Per-Engine Resources/ Breakdown

This is the section you said was missing. Every engine carries the SAME shape (innovations 9, 10) but with engine-specific files. Below is the full file-by-file roster:

### 00_CORE — Orchestration Brain
- `resources/routing-matrix.md` — intent → engine selection (full table)
- `resources/complexity-scoring.md` — FCI / BFRI / MFRI / CRI math
- `resources/maturity-rubric.md` — 0–10 layer scoring
- `resources/mode-selection.md` — lite/pro/apex auto-pick logic
- `resources/failure-modes.md` — orchestration failure runbook
- `resources/anti-patterns.md` — orchestration anti-patterns
- `templates/`: session-manifest, decision-trace, nexus-lock

### 0A_ANTISLOP — Preventive Quality Guardrails  [innovation #14]
- `resources/hard-block-doctrine.md` — what agents can NEVER do (with reasoning)
- `resources/anti-mocking-philosophy.md` — "never mock what you can use for real"
- `resources/per-agent-isolation.md` — git worktree pattern for multi-agent flows
- `resources/strictest-lint-config.md` — ESLint at zero tolerance
- `resources/strictest-tsconfig.md` — strict + noUncheckedIndexedAccess + exactOptionalPropertyTypes
- `resources/agent-logging-protocol.md` — what gets logged, where, format
- `resources/failure-modes.md` — slop symptoms (e.g., "AI generated `any` everywhere")
- `resources/anti-patterns.md` — concrete slop catalog (e.g., over-mocking, fake test passing)
- `templates/`: husky-init.sh, isolate-agent.sh, nexus-standards.yaml, eslint.strictest.json, tsconfig.strictest.json, docker-compose.test-real.yml

### 0H_HERMES — Self-Improvement Loop  [innovation #15]
- `resources/feedback-loop-architecture.md` — the full reconciliation cycle
- `resources/reconciliation-doctrine.md` — predicted vs actual delta computation
- `resources/pattern-detection.md` — rolling-window analysis across sessions
- `resources/confidence-recalibration.md` — when to demote DEFINITIVE → RECOMMENDED
- `resources/auto-amend-rules.md` — when to auto-add to failure-modes/anti-patterns
- `resources/consent-boundary.md` — HERMES never auto-applies, always proposes via PR
- `resources/failure-modes.md` — when HERMES misreads a session
- `resources/anti-patterns.md` — over-fitting / under-fitting on small N
- `templates/`: feedback-event.json, proposal.yaml, calibration-report.md, weekly-digest.md

### 01_FORGE — UX/IA/JTBD/PRD  [src: M01]
- `resources/jtbd-framework.md`, `ia-protocols.md`, `nav-decision-tree.md`, `friction-calibration.md`, `form-ux-doctrine.md`, `progressive-disclosure.md`, `content-hierarchy.md`, `failure-modes.md`, `anti-patterns.md`, `claude-md-generator.md`
- `templates/`: prd, persona, jtbd-canvas, claude-md, brand-brief

### 02_INSIGHT — Analytics + CRO  [src: M16]
- `resources/event-taxonomy.md`, `privacy-first-stacks.md`, `cro-doctrine.md`, `cta-psychology.md`, `ab-testing-protocol.md`, `funnel-design.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: events.ts (typed event union), funnel.json, ab-test-card, gdpr-consent-banner

### 03_PALETTE — OKLCH + Harmony + Shadow + Gradient  [src: M02]
- `resources/oklch-primer.md`, `harmony-decision-tree.md`, `cultural-conflicts.md`, `shadow-elevation.md`, `gradient-doctrine.md`, `border-radius-by-aesthetic.md`, `data-viz-palettes.md`, `colorblind-simulation.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: tokens-color.css, elevation.css, gradient-mesh.css, noise-overlay.svg, palette-generator.html

### 04_TYPE — Modular Scale + Fluid + Font Loading  [src: M03]
- `resources/modular-scales.md` (1.250/1.333/1.414/1.618), `fluid-clamp-formula.md`, `font-pairing-table.md` (60+ pairings), `font-loading-protocol.md`, `reading-comfort.md`, `kerning-tracking.md`, `variable-font-axes.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: tokens-type.css, font-loading.html (preload+swap+optional), font-faces.css

### 05_MOTION — 12 Principles + View Transitions + Choreography  [src: M06]
- `resources/12-principles-applied.md`, `duration-easing-tokens.md`, `view-transitions-api.md`, `intersection-observer-protocol.md`, `parallax-architecture.md`, `stagger-choreography.md`, `reduced-motion-mapping.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: tokens-motion.css, scroll-reveals.tsx, view-transitions.html, motion-presets.ts

### 06_LAYOUT — Viewport + Responsive + Print  [src: M04]
- `resources/viewport-units-reference.md` (svh/lvh/dvh/cqw/cqi), `named-zones.md` (Micro→Ultra), `layout-per-zone.md`, `orientation-handling.md`, `foldable-spanning.md`, `print-stylesheet-doctrine.md`, `high-dpi-image-set.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: viewport.css, responsive-grid.css, print.css, image-set-bg.css

### 07_COMPONENTS — 3-Tier Tokens + Anatomy + State  [src: M05]
- `resources/three-tier-tokens.md`, `component-anatomy.md` (base/variant/size/state/slot), `state-mgmt-decision-tree.md`, `file-folder-architecture.md`, `slot-architecture.md`, `error-state-design.md`, `loading-state-decision.md` (skeleton/spinner/progress/none), `failure-modes.md`, `anti-patterns.md`
- `templates/`: tokens-component.css, component.zod.ts, component.template.tsx, hook.template.ts, error-boundary.tsx

### 08_A11Y — POUR + Keyboard + ARIA  [src: M07]
- `resources/wcag-2.2-aa-checklist.md`, `pour-principles.md`, `keyboard-navigation.md`, `focus-management.md` (modal/inert/trap), `aria-patterns-per-component.md` (accordion/dialog/menu/tabs/table), `live-regions.md`, `axe-in-ci.md`, `screen-reader-testing.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: aria-patterns.tsx (12 patterns), focus-trap.ts, skip-link.html, axe.config.js

### 09_BUILD — Next 15 RSC + Commerce + Email  [src: v3 BUILD slimmed]
- `resources/rsc-doctrine.md` ("use client" boundary), `streaming-suspense.md`, `commerce-stripe-deep.md` (subs/dunning/tax/idempotency), `email-deliverability.md`, `i18n-icu-rtl.md`, `monorepo-turborepo.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: route-handler.template.ts, server-action.template.ts, stripe-webhook.template.ts, email.template.tsx

### 10_API — REST + GraphQL + tRPC + Versioning  [src: M12]
- `resources/rest-resource-naming.md`, `http-method-semantics.md`, `status-codes-precision.md`, `versioning-strategy.md`, `graphql-security.md` (depth/complexity/persisted), `trpc-patterns.md`, `error-envelope.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: openapi.template.yaml, error-envelope.ts, trpc-router.template.ts, response-envelope.ts

### 11_DATA — Schema + Indexing + N+1 + Scaling  [src: M13]
- `resources/normalization-3nf.md`, `indexing-strategy.md` (FK/composite/partial/cover), `n-plus-1-prevention.md`, `dataloader-pattern.md`, `read-replica-routing.md`, `sharding-decision-tree.md`, `connection-pool-formula.md`, `migration-doctrine.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: schema.template.prisma, migration.template.sql, dataloader.template.ts, index-plan.template.json

### 12_SYNC — Realtime + Offline + Queues + Webhooks  [NEW]
- `resources/realtime-decision-tree.md` (WS/SSE/long-poll), `crdt-yjs-liveblocks.md`, `local-first-stacks.md` (Replicache/ElectricSQL/RxDB), `offline-queue.md`, `background-jobs.md` (Inngest/Trigger.dev/BullMQ), `webhook-reliability.md` (idempotency/HMAC/replay/DLQ), `failure-modes.md`, `anti-patterns.md`
- `templates/`: realtime-channel.template.ts, webhook-handler.template.ts, idempotency-key.ts, dead-letter-queue.ts

### 13_AI — RAG + Agents + AI SDK  [src: v3 AI deepened]
- `resources/rag-patterns.md` (carry from v3), `vector-db-selection.md`, `embeddings-strategy.md`, `agents-doctrine.md`, `ai-sdk-streaming.md`, `prompt-engineering.md`, `model-routing.md` (cheap-first), `failure-modes.md`, `anti-patterns.md`
- `templates/`: rag-pipeline.template.ts, agent.template.ts, streaming-ui.template.tsx, prompts.versioned.json

### 14_EVAL — LLM Evals + Golden Sets + Cost Routing  [NEW]
- `resources/golden-set-design.md`, `llm-as-judge.md`, `hallucination-detection.md`, `prompt-versioning.md`, `regression-tests-on-prompts.md`, `cost-vs-quality-tier-routing.md`, `eval-thresholds.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: golden-set.jsonl, eval.template.ts, judge-prompt.template.md, eval-thresholds.json

### 15_SECURE — 11-Layer Security  [src: M08 full]
- `resources/layer-1-dns.md`, `layer-2-network.md`, `layer-3-tls.md`, `layer-4-headers-csp.md` (full CSP construction protocol), `layer-5-gateway-waf.md`, `layer-6-auth-jwt-abac.md`, `layer-7-input-validation.md` (SQL/NoSQL/SSRF/XXE/proto-poll/ReDoS/cmd), `layer-8-file-upload.md` (9-step), `layer-9-data.md` (encryption/least-priv/soft-delete), `layer-10-infra.md` (vault/container/IaC), `layer-11-audit-log.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: csp.template.txt, headers.template.json, helmet.config.ts, file-upload.template.ts, threat-model.template.md, audit-log.schema.sql

### 16_PERFORM — CWV + Caching + Edge + Streaming  [src: M09]
- `resources/cwv-deep.md` (LCP/INP/CLS targets and fix recipes), `image-pipeline.md` (AVIF→WebP→fallback), `js-bundle-architecture.md`, `css-delivery.md` (critical CSS), `caching-multi-layer.md` (browser/CDN/Redis/DB), `rendering-decision-table.md` (SSG/ISR/SSR/CSR/Streaming), `edge-decision-tree.md`, `speculation-rules-api.md`, `web-workers-wasm.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: budget.template.json (Lighthouse CI), preload.template.html, speculation-rules.html, image.template.tsx (Next/Image config)

### 17_GOVERN — Evidence Debugging + Compliance  [src: v3 GOVERN slim + compliance]
- `resources/5-phase-protocol.md` (carry from v3), `bug-type-strategies.md`, `safety-gates.md`, `escalation-protocol.md`, `ripple-check.md`, `gdpr-dsar-automation.md`, `ccpa-doctrine.md`, `data-retention-enforcement.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: incident-report.template.md, runbook.template.md, dsar-pipeline.template.ts

### 18_TEST — Testing Trophy + Visual Reg + a11y CI  [src: M14]
- `resources/testing-trophy.md`, `static-analysis-strict.md` (no-any, noUncheckedIndexedAccess), `unit-vs-integration.md`, `e2e-playwright.md`, `visual-regression.md` (Chromatic/Percy/Playwright), `a11y-in-ci.md` (axe-core), `coverage-targets.md`, `mock-strategy.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: playwright.config.template.ts, vitest.config.template.ts, axe.test.template.ts, chromatic.template.yml

### 19_SHIP — CI/CD + Blue-Green + Canary + IaC  [src: v3 SHIP deepened]
- `resources/ci-pipeline.md` (PR + main triggers), `blue-green-vs-canary.md`, `iac-terraform.md`, `iac-pulumi.md`, `immutable-infrastructure.md`, `secrets-vault.md`, `feature-flags-as-killswitch.md`, `rollback-doctrine.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: github-actions.template.yml, pipeline.template.yaml, terraform.template.tf, rollback-plan.template.md

### 20_OBSERVE — Three Pillars + RUM + Synthetic  [src: M15.2]
- `resources/three-pillars.md` (logs/metrics/traces), `structured-json-logging.md`, `opentelemetry-trace-propagation.md`, `rum-cwv.md` (Vercel Analytics/CrUX), `synthetic-monitoring.md` (Checkly/Datadog), `error-monitoring-sentry.md`, `pii-scrubbing-pipeline.md`, `slo-design.md`, `anomaly-detection.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: slos.template.yaml, dashboards.template.json, alert-rules.template.yaml, otel.config.template.ts, sentry.config.template.ts

### 21_SEO — Technical + Crawl Budget + Pillar-Cluster + Intl  [src: M10]
- `resources/crawl-budget-optimization.md`, `sitemap-architecture.md` (index + 50k limit), `url-architecture-rules.md`, `international-hreflang.md`, `pillar-cluster-topical-authority.md`, `keyword-cannibalization-audit.md`, `content-freshness-protocol.md`, `schema-org-per-page-type.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: sitemap-index.template.xml, robots.template.txt, schema.template.jsonld, hreflang.template.html, keyword-map.template.json

### 22_GEO — LLM Citation + Entity + AEO  [src: M11]
- `resources/ai-crawler-ecosystem.md` (GPTBot/ClaudeBot/PerplexityBot/etc), `opt-in-vs-opt-out.md`, `citation-architecture.md`, `question-first-content.md`, `definition-density.md`, `data-originality-premium.md`, `aeo-doctrine.md`, `entity-establishment-protocol.md` (Wikidata/Wikipedia/NAP), `llms-txt-protocol.md`, `failure-modes.md`, `anti-patterns.md`
- `templates/`: llms.template.txt, robots-ai.template.txt, faq.template.jsonld, entity-map.template.json, aeo-paragraph.template.md

### Operator Layer (carried from v3 + contracts added)
- **`90_MEMORY/`** — cross-session context, project memory, decision tracking
- **`91_PORTFOLIO/`** — personal site, case studies, show-don't-tell
- **`92_FREELANCE/`** — proposals, scoping, pricing, contracts
- **`93_MOBILE/`** — React Native / Expo (clearly marked NOT web; cross-references `06_LAYOUT` for web responsive)

---

## Detailed_Info.md ↔ APEX engine cross-reference

This is the audit trail you wanted — every section of `Detailed_Info.md` mapped to its v4 home so nothing falls through:

| Detailed_Info Section | APEX Engine | Resource file |
|---|---|---|
| M01.1 Pre-Design Intelligence | 01_FORGE | `jtbd-framework.md` |
| M01.2 Information Architecture | 01_FORGE | `ia-protocols.md` + `nav-decision-tree.md` + `content-hierarchy.md` |
| M01.3 Interaction Design | 01_FORGE + 07_COMPONENTS | `friction-calibration.md` + `progressive-disclosure.md` + `error-state-design.md` |
| M01.3 Form UX | 07_COMPONENTS | `form-ux-doctrine.md` |
| M01.3 Skeleton/Spinner Decision | 07_COMPONENTS | `loading-state-decision.md` |
| M02.1 OKLCH + Harmony | 03_PALETTE | `oklch-primer.md` + `harmony-decision-tree.md` + `cultural-conflicts.md` |
| M02.2 Shadow Elevation | 03_PALETTE | `shadow-elevation.md` |
| M02.3 Gradients | 03_PALETTE | `gradient-doctrine.md` |
| M02.4 Border Radius | 03_PALETTE + 07_COMPONENTS | `border-radius-by-aesthetic.md` |
| M02.5 Illustration/Icon/Photo | 03_PALETTE | `data-viz-palettes.md` + icon-system rules |
| M03.1 Modular Scale | 04_TYPE | `modular-scales.md` |
| M03.2 Font Pairing | 04_TYPE | `font-pairing-table.md` |
| M03.3 Reading Comfort | 04_TYPE | `reading-comfort.md` + `kerning-tracking.md` |
| M04.1 Viewport Units | 06_LAYOUT | `viewport-units-reference.md` |
| M04.2 Breakpoint Strategy | 06_LAYOUT | `named-zones.md` |
| M04.3 Layout per Zone | 06_LAYOUT | `layout-per-zone.md` |
| M04.4 Orientation/Foldable/Print | 06_LAYOUT | `orientation-handling.md` + `foldable-spanning.md` + `print-stylesheet-doctrine.md` |
| M05.1 Three-Tier Tokens | 07_COMPONENTS | `three-tier-tokens.md` |
| M05.2 Component Anatomy | 07_COMPONENTS | `component-anatomy.md` + `slot-architecture.md` |
| M05.3 State Management | 07_COMPONENTS | `state-mgmt-decision-tree.md` |
| M05.4 File Architecture | 07_COMPONENTS | `file-folder-architecture.md` |
| M06.1 Animation Philosophy | 05_MOTION | `12-principles-applied.md` + `reduced-motion-mapping.md` |
| M06.2 Animation Tokens | 05_MOTION | `duration-easing-tokens.md` + `stagger-choreography.md` |
| M06.3 Scroll + View Transitions | 05_MOTION | `intersection-observer-protocol.md` + `view-transitions-api.md` + `parallax-architecture.md` |
| M07.1 WCAG/POUR | 08_A11Y | `wcag-2.2-aa-checklist.md` + `pour-principles.md` |
| M07.2 Keyboard Navigation | 08_A11Y | `keyboard-navigation.md` + `focus-management.md` |
| M07.3 ARIA Architecture | 08_A11Y | `aria-patterns-per-component.md` + `live-regions.md` |
| M08.1 11-Layer Security | 15_SECURE | `layer-1-dns.md` through `layer-11-audit-log.md` |
| M08.4 CSP Construction | 15_SECURE | `layer-4-headers-csp.md` |
| M08.6 Auth/JWT/ABAC | 15_SECURE + 09_BUILD | `layer-6-auth-jwt-abac.md` |
| M08.7 Input Validation | 15_SECURE | `layer-7-input-validation.md` |
| M08.8 File Upload | 15_SECURE | `layer-8-file-upload.md` |
| M08.10 Infrastructure | 15_SECURE + 19_SHIP | `layer-10-infra.md` + `iac-terraform.md` |
| M08.11 Audit Log | 15_SECURE + 20_OBSERVE | `layer-11-audit-log.md` + `pii-scrubbing-pipeline.md` |
| M09.1 Core Web Vitals | 16_PERFORM | `cwv-deep.md` |
| M09.2 Asset Pipeline | 16_PERFORM | `image-pipeline.md` + `js-bundle-architecture.md` + `css-delivery.md` |
| M09.3 Caching | 16_PERFORM | `caching-multi-layer.md` |
| M09.4 Rendering Decision | 16_PERFORM | `rendering-decision-table.md` |
| M09.5 Edge Computing | 16_PERFORM | `edge-decision-tree.md` |
| M09.6 Speculation/Workers/WASM | 16_PERFORM | `speculation-rules-api.md` + `web-workers-wasm.md` |
| M10.1 Crawl Budget + Sitemap + URL + Intl | 21_SEO | `crawl-budget-optimization.md` + `sitemap-architecture.md` + `url-architecture-rules.md` + `international-hreflang.md` |
| M10.2 Pillar-Cluster | 21_SEO | `pillar-cluster-topical-authority.md` + `keyword-cannibalization-audit.md` |
| M10.3 Schema.org | 21_SEO | `schema-org-per-page-type.md` |
| M11.1-2 AI Crawlers + robots.txt | 22_GEO | `ai-crawler-ecosystem.md` + `opt-in-vs-opt-out.md` + `llms-txt-protocol.md` |
| M11.3 Citation Architecture + AEO | 22_GEO | `citation-architecture.md` + `question-first-content.md` + `aeo-doctrine.md` + `data-originality-premium.md` |
| M11.4 Entity Establishment | 22_GEO | `entity-establishment-protocol.md` |
| M12.1 REST | 10_API | `rest-resource-naming.md` + `http-method-semantics.md` + `status-codes-precision.md` + `versioning-strategy.md` |
| M12.2 GraphQL Security | 10_API | `graphql-security.md` |
| M13.1 Schema Design | 11_DATA | `normalization-3nf.md` + `indexing-strategy.md` + `n-plus-1-prevention.md` |
| M13.2 Database Scaling | 11_DATA | `read-replica-routing.md` + `sharding-decision-tree.md` + `connection-pool-formula.md` |
| M14.1 Testing Trophy | 18_TEST | `testing-trophy.md` + `static-analysis-strict.md` + `visual-regression.md` + `a11y-in-ci.md` |
| M15.1 CI/CD | 19_SHIP | `ci-pipeline.md` + `blue-green-vs-canary.md` + `iac-terraform.md` |
| M15.2 Observability | 20_OBSERVE | `three-pillars.md` + `opentelemetry-trace-propagation.md` + `rum-cwv.md` + `error-monitoring-sentry.md` |
| M16.1 Analytics | 02_INSIGHT | `event-taxonomy.md` + `privacy-first-stacks.md` |
| M16.2 CRO | 02_INSIGHT | `cro-doctrine.md` + `cta-psychology.md` + `ab-testing-protocol.md` |

## Engine-by-engine new content (high level)

### Layer 1 — INTELLIGENCE
- **`01_FORGE`** — keep v3 IDEATE/EVALUATE/REVIEW modes; ADD JTBD framework, card-sorting protocol, navigation decision tree, friction calibration, progressive disclosure decision table from M01
- **`02_INSIGHT`** [NEW] — event taxonomy (verb_noun naming), privacy-first analytics (Plausible/PostHog), CRO doctrine (above-the-fold rules, CTA psychology), A/B testing protocol with stat-sig requirements

### Layer 2 — DESIGN SYSTEM
- **`03_PALETTE`** [NEW] — OKLCH-only working space, 12-step scale generation, harmony decision table (mono/analog/comp/triadic), cultural color flagging, 60-30-10 enforcement, shadow elevation 6-tier, gradient OKLCH-interp anti-pattern, illustration/icon direction
- **`04_TYPE`** [NEW] — modular scale (1.250/1.333/1.414/1.618), fluid clamp generator, 6-pairing decision table, font-loading protocol (subset, preload, font-display), reading comfort (45-75ch, line-height scale)
- **`05_MOTION`** — keep v3 base; ADD 12 principles applied to UI, full duration/easing token tables, View Transitions API patterns, Intersection Observer protocol

### Layer 3 — INTERFACE
- **`06_LAYOUT`** — keep v3 4-tier responsive; ADD full viewport unit reference (svh/lvh/dvh, cqw/cqi), named zones (Micro→Ultra), orientation handling, foldable spanning, print stylesheet, high-DPI image-set
- **`07_COMPONENTS`** [NEW] — 3-tier token architecture (primitive/semantic/component), full component anatomy (base/variant/size/state/slot), state-mgmt decision tree (local/lifted/context/server/global), 250-line file law, full file/folder architecture
- **`08_A11Y`** [NEW] — WCAG 2.2 AA/AAA, POUR principles, keyboard navigation system, focus management (modal/inert), ARIA architecture per component, live regions, axe-core in CI

### Layer 4 — ENGINE
- **`09_BUILD`** — keep v3 Next.js + payments + email; SLIM by moving API to 10_API, state-mgmt to 07_COMPONENTS; ADD RSC streaming/Suspense doctrine, "use client" boundary strategy
- **`10_API`** [NEW] — REST resource naming, HTTP method semantics, status code precision, versioning strategy, GraphQL security (depth limit, persisted queries, introspection off), tRPC patterns
- **`11_DATA`** — keep v3; ADD 3NF baseline, indexing strategy (FK/composite/partial/cover), N+1 prevention via DataLoader, sharding decision tree, connection-pool formula
- **`12_SYNC`** [NEW] — realtime decision tree (WebSocket/SSE/long-poll), CRDT/Yjs/Liveblocks, local-first (Replicache/ElectricSQL), offline queue, background jobs (Inngest/Trigger.dev), webhook reliability (idempotency, HMAC, replay, DLQ)
- **`13_AI`** — keep v3 RAG/agents
- **`14_EVAL`** [NEW] — golden datasets, LLM-as-judge, hallucination detection, prompt versioning, regression tests on prompts, cost-vs-quality tier routing

### Layer 5 — HARDENING
- **`15_SECURE`** [NEW] — full 11-layer model from M08: DNS/DNSSEC, network DDoS, TLS 1.3, full HTTP headers + CSP construction, SRI, API gateway/WAF, JWT+ABAC, input validation (SQL/NoSQL/SSRF/XXE/proto-pollution/ReDoS/cmd injection), 9-step file upload security, data layer (encryption at rest/transit, least-priv DB users), infra (secrets vault, container hardening), audit log
- **`16_PERFORM`** [NEW] — CWV deep spec (LCP/INP/CLS targets and fixes), asset pipeline (image chain, JS bundle, CSS delivery), multi-layer caching (browser/CDN/Redis/DB), rendering decision table (SSG/ISR/SSR/CSR/Streaming), edge computing decision, Speculation Rules API, Web Workers, WASM
- **`17_GOVERN`** — keep v3 5-phase debugging; SLIM security (moved to 15_SECURE), ADD compliance-as-code (GDPR DSAR, CCPA, retention enforcement)
- **`18_TEST`** [NEW] — Testing Trophy (static/unit/integration/E2E), visual regression (Chromatic/Percy/Playwright), axe-core in CI, jest-axe component tests

### Layer 6 — DELIVERY
- **`19_SHIP`** — keep v3; ADD blue-green vs canary decision, IaC (Terraform/Pulumi), immutable infra
- **`20_OBSERVE`** [NEW] — three pillars (logs/metrics/traces), structured JSON logging, OpenTelemetry trace propagation, RUM (Vercel Analytics/CrUX), synthetic monitoring (Checkly), Sentry with PII scrubbing, anomaly detection

### Layer 7 — GROWTH
- **`21_SEO`** — keep v3 base; ADD crawl budget optimization, sitemap index architecture, URL architecture rules, international SEO with hreflang, pillar-cluster topical authority, keyword cannibalization audit
- **`22_GEO`** — keep v3 base; ADD AI crawler ecosystem (GPTBot/ClaudeBot/PerplexityBot/etc), opt-in vs opt-out strategy, citation architecture, question-first content, definition density, data originality premium, AEO doctrine, entity establishment protocol

## Quality Gate Matrix (the unified runnable)

`scripts/nexus-gate.mjs` runs gates from every engine:

```
DESIGN GATE       → tokens-only check, 4px grid validate, OKLCH palette validate
A11Y GATE         → axe-core scan, keyboard tab-order test, focus-visible audit
CODE GATE         → tsc strict, eslint zero-warn, no-any check, secret scan
PERF GATE         → Lighthouse CI thresholds, bundle-size check, image-format audit
SECURITY GATE     → headers (securityheaders.com A+), CSP no-unsafe, npm audit, OWASP
SEO GATE          → unique titles, alt text, schema validate (Rich Results), sitemap valid
GEO GATE          → robots.txt AI-crawler check, FAQ schema present, entity NAP consistent
CONTRACT GATE     → all engine contracts validate against schemas
TOKEN GATE        → all SKILL.md within token budget
```

Single command. Single pass/fail. CI-ready.

## Migration from v3 (zero loss)

| v3 Engine | v4 Destination |
|---|---|
| `00_ORCHESTRATE` | → `00_CORE` (rebuilt with contract validator) |
| `01_FORGE` | → `01_FORGE` (deepened with M01) |
| `02_DESIGN` | → split into `03_PALETTE` + `04_TYPE` + `06_LAYOUT` + `07_COMPONENTS` |
| `03_MOTION` | → `05_MOTION` (deepened) |
| `04_BUILD` | → split into `09_BUILD` + `10_API` + (state to `07_COMPONENTS`) |
| `05_DATA` | → `11_DATA` (deepened) |
| `06_CONTENT` | → split into `21_SEO` + `22_GEO` |
| `07_SHIP` | → `19_SHIP` + (observability to `20_OBSERVE`) |
| `08_GOVERN` | → `17_GOVERN` (debugging only) + `15_SECURE` (security 11-layer) |
| `09_AI` | → `13_AI` |
| `10_MOBILE` | → `OPERATOR_LAYER/93_MOBILE` (clearly marked native-only) |
| `11_MEMORY` | → `OPERATOR_LAYER/90_MEMORY` |
| `12_PORTFOLIO` | → `OPERATOR_LAYER/91_PORTFOLIO` |
| `13_FREELANCE` | → `OPERATOR_LAYER/92_FREELANCE` |
| — | NEW: `02_INSIGHT`, `08_A11Y`, `12_SYNC`, `14_EVAL`, `16_PERFORM`, `18_TEST`, `20_OBSERVE` |

`NEXUS_v3_FINAL/` stays untouched as fallback.

### Migration steps (concrete, ordered)

1. **Copy operator engines verbatim** from `NEXUS_v3_FINAL/NEXUS_v3/{10_MOBILE,11_MEMORY,12_PORTFOLIO,13_FREELANCE}` → `NEXUS_v4_APEX/OPERATOR_LAYER/{93_MOBILE,90_MEMORY,91_PORTFOLIO,92_FREELANCE}`. Then add `_genome.yaml` + `_capability.yaml` + contract emit/consume to each. **`90_MEMORY` is then promoted out of `OPERATOR_LAYER/` to its own `MEMORY_LAYER/` per innovation #18 — this is the only structural promotion.**
2. **Read v3 SKILL bodies as source material** (not literal copy) for: `01_FORGE` ← v3 `01_FORGE`, `05_MOTION` ← v3 `03_MOTION`, `09_BUILD` ← v3 `04_BUILD` (Next.js sections), `11_DATA` ← v3 `05_DATA`, `13_AI` ← v3 `09_AI`, `17_GOVERN` ← v3 `08_GOVERN` (debug sections), `19_SHIP` ← v3 `07_SHIP` (deploy sections), `21_SEO` ← v3 `06_CONTENT` (SEO sections).
3. **Split v3 `02_DESIGN`** across 4 v4 engines using existing v3 tactics as resource seeds.
4. **Split v3 `04_BUILD`** — keep RSC/Next sections in `09_BUILD`, move state-mgmt content to `07_COMPONENTS`, move API patterns to `10_API`.
5. **Split v3 `06_CONTENT`** — SEO → `21_SEO`, AI/LLM → `22_GEO`.
6. **Split v3 `08_GOVERN`** — debugging → `17_GOVERN`, security → `15_SECURE` (then deepen with full 11-layer model).
7. **NEW engines** (`02_INSIGHT`, `08_A11Y`, `12_SYNC`, `14_EVAL`, `16_PERFORM`, `18_TEST`, `20_OBSERVE`) build from `Detailed_Info.md` sections only (no v3 source).
8. **Validation**: every v3 file referenced by a user during the past 30 days (we can grep the user's notes/projects) must have its content traceable to a v4 location via the `Detailed_Info.md ↔ APEX engine` cross-reference table.

### v3 deprecation policy

- `NEXUS_v3_FINAL/` is **read-only** during v4 development. No edits, no deletions.
- Once v4 reaches "validate" milestone, mark v3 with a `DEPRECATED.md` pointing to v4.
- Users can still invoke v3 via `nexus install --version 3` (engine modularity supports this per innovation #17).
- 6-month overlap before considering archive.

## Build sequencing — phased approach (addresses scope risk)

Building all 25 engines + 27 innovations in one go is high-risk. We sequence into 4 phases. Each phase is shippable and validates the foundations before scaling.

```mermaid
graph LR
    P0[Phase 0: Scaffold + Style Reference] --> P1[Phase 1: META Vertical Slice]
    P1 --> P2[Phase 2: Domain Layer Build]
    P2 --> P3[Phase 3: Polish + Validate]
```

### Phase 0 — Scaffold (1-2 sessions)
- Folder structure, READMEs, CONVENTIONS.md, all 4 example yaml files
- `_style-reference/` exemplar pack (innovation #16)
- `nexus.lock.yaml` + `nexus.project.yaml` + `nexus.installed.yaml` + `nexus.standards.yaml` examples
- Stub `_genome.yaml` + `_capability.yaml` for every engine (just metadata, no SKILL body yet)

### Phase 1 — META Vertical Slice (3-4 sessions) — **THE VALIDATION GATE**
Build `00_CORE` + `0A_ANTISLOP` + `0H_HERMES` + `0P_PLUGINS` utility + `90_MEMORY` + ONE proof engine end-to-end (`03_PALETTE` is the recommended choice — it has the most concrete contract output).

Outcomes that MUST work end-to-end before Phase 2:
1. User runs `nexus session "build a luxury e-commerce palette"` → `00_CORE` reads `nexus.project.yaml` (innovation #18 incl. critical-implementation-rules section), routes to `03_PALETTE`
2. `0A_ANTISLOP` SessionStart hook fires (innovation #20), validates standards
3. `0P_PLUGINS` runs health-check on caveman/cgr/cck. Whether plugins are installed or absent, session proceeds (R17 fallback test). If absent: `[plugin-fallback]` logged.
4. **Two-Pass Contract Validator (innovation #26) Pass-1 runs in <2s**: validates `03_PALETTE` SKILL.md + contracts against the 14 deterministic rules. JSON report saved.
5. **Engine Customization Layer (innovation #25)**: place `nexus.custom/03_PALETTE.yaml` with one scalar override (e.g., `default-color-space: LCH`); session activation merges 4 layers correctly; `nexus customize show 03_PALETTE` displays merged config.
6. `03_PALETTE` emits `tokens-color.json` contract; `90_MEMORY` PostToolUse hook caveman-compresses the decision via wrapped `caveman-compress` plugin OR native lite (innovations #19 + #20)
7. `nexus compress nexus.project.yaml --validate` runs round-trip validation (innovation #27); spawns reconstructor subagent; produces validation-report.md with PASS status
8. `0H_HERMES` reconciles outcome at SessionEnd, queues 1 proposal (innovation #15) using one elicitation method to deepen it
9. User runs `nexus hermes review` and approves/rejects the proposal; STEP-04 halt-before-approval rule observed
10. User runs `nexus verify-work` (innovation #23 BMAD-derived); 5-step concern-ordered review walks through the palette deliverable; user approves
11. **Spawn `adversarial-reviewer` + `edge-case-hunter` in parallel** on the emitted contract (innovation #21); both produce orthogonal findings in proper format; subagent-doctrine-no-llm-roleplay test passes
12. User runs `nexus stats` and sees real token-savings numbers (innovation #19)
13. User runs `nexus project show --full` and sees expanded decision log; `nexus project show` shows compressed
14. `no-bmad-layer1-shape` test passes (R11) — no persona names / agent codes / Party Mode patterns anywhere

If Phase 1 doesn't deliver these 14 outcomes, **STOP** and fix architecture before Phase 2.

### Phase 2 — Domain Layer Build (10-15 sessions)
Build remaining 21 domain engines in dependency order:
- INTELLIGENCE: `01_FORGE` then `02_INSIGHT`
- DESIGN SYSTEM: `04_TYPE` then `05_MOTION`
- INTERFACE: `06_LAYOUT`, `07_COMPONENTS`, `08_A11Y`
- ENGINE: `09_BUILD`, `10_API`, `11_DATA`, `12_SYNC`, `13_AI`, `14_EVAL`
- HARDENING: `15_SECURE`, `16_PERFORM`, `17_GOVERN`, `18_TEST`
- DELIVERY: `19_SHIP`, `20_OBSERVE`
- GROWTH: `21_SEO`, `22_GEO`

Each engine ships with: `SKILL.md` + `_genome.yaml` + `_capability.yaml` + 1 contract + 1 template + 1 failure-mode + 1 anti-pattern + 1 subagent (innovation #21) + 1 test.

### Phase 3 — Polish + Validate (3-4 sessions)
- Add Tree-sitter graph (innovation #22) — only after engines emit contracts so the graph can index them
- Add `verify-work` UAT phase (innovation #23) — after orchestration is proven
- Add seeds/threads (innovation #24)
- Run full validation suite from the `validate` todo
- Write Migration script that walks `NEXUS_v3_FINAL/` → maps content → produces a checklist

### Phase deliverable summary

| Phase | Engines built | Innovations active | Sessions |
| --- | --- | --- | --- |
| 0 | 0 (just scaffold + stubs) | #16 (_style-reference/) | 1-2 |
| 1 | 4 (META + 90_MEMORY + 1 proof) | #1, #2, #3, #4, #5, #6, #7 (L1/L2/L3), #14, #15 (w/ elicitation), #17 (4-layer merge), #18 (w/ critical-implementation-rules), #19, #20, **#21 (4 BMAD-derived reviewers proving on the proof engine)**, **#23 (5-step concern-ordered)**, **#25 (Engine Customization)**, **#26 (Two-Pass Validator Pass-1)**, **#27 (Lossless Compression Proof)** | 3-4 |
| 2 | +21 (all domain) | + #8, #9, #10, #11, #12, #13 | 10-15 |
| 3 | 25 (full) | + #22, #24, #26 Pass-2 | 3-4 |
| **Total** | **25** | **27** | **17-25 sessions** |

**Note:** #25, #26 (Pass-1), #27, #21 (subagents), #23 (5-step), #18 (critical-rules) are pulled forward into Phase 1 because they are **structural** — they shape every engine that comes in Phase 2. Building them after Phase 2 would force retrofitting all 21 engines. Pulling forward keeps Phase 2 a copy-the-pattern exercise, not an architectural revision.

## Templates — concrete output examples per engine (excerpts)

You said templates were missing. Here's what each engine's primary template will look like (kept concise — full versions go in each engine's `templates/` folder during build):

### `01_FORGE/templates/prd.template.md`
```markdown
# PRD: <Feature Name>

## Problem  [conf: DEFINITIVE]
<one sentence>

## Persona  [src: 01_FORGE/contracts/persona.json]
- Primary: <named persona — not "users">
- JTBD: <"hire this product to do ___">

## Acceptance Criteria  [emits: contracts/ac.json]
- [ ] Given <ctx>, when <action>, then <outcome>
- [ ] Performance: LCP < 2.5s mobile [src: M09.1]
- [ ] A11y: WCAG 2.2 AA [src: M07.1]
- [ ] Responsive: 375 / 768 / 1280 / 1920 [src: M04.2]

## Non-Goals
<explicit out-of-scope>

## Decision Trace
<auto-emitted to contracts/decisions.log.yaml>
```

### `03_PALETTE/templates/tokens-color.css`
```css
/* AUTO-GENERATED from 03_PALETTE — do not edit by hand */
/* [src: Detailed_Info#M02.1, oklch.com] [conf: DEFINITIVE] */
:root {
  --primitive-blue-50:  oklch(0.97 0.02 250);
  --primitive-blue-100: oklch(0.93 0.04 250);
  /* ... 12-step scale per color, generated by fixing chroma+hue, walking L */
  --primitive-blue-500: oklch(0.55 0.18 250);
  /* ... */
  --primitive-blue-950: oklch(0.18 0.06 250);
}
[data-theme="dark"] { /* semantic remap only — never primitive */ }
```

### `10_API/templates/openapi.template.yaml`
```yaml
openapi: 3.1.0
info:
  title: <project>
  version: v1
paths:
  /api/v1/<resource>:
    get:
      responses:
        '200': { $ref: '#/components/schemas/EnvelopeSuccess' }
        '422': { $ref: '#/components/schemas/EnvelopeValidation' }
        '429': { $ref: '#/components/schemas/EnvelopeRateLimit' }
components:
  schemas:
    EnvelopeSuccess: { ... }  # { data, error: null, meta }
    EnvelopeError:   { ... }  # { data: null, error: { code, message } }
```

### `15_SECURE/templates/csp.template.txt`
```
# Phase 1: Report-Only (deploy first, observe 2 weeks)
Content-Security-Policy-Report-Only: default-src 'self';
  script-src 'self' 'nonce-{NONCE}' 'strict-dynamic';
  style-src 'self' 'nonce-{NONCE}';
  img-src 'self' data: https://cdn.example.com;
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
  report-uri /csp-report;
# [src: M08.4] — no unsafe-inline, no unsafe-eval
```

### `16_PERFORM/templates/budget.template.json`
```json
{
  "ci": {
    "collect": { "url": ["https://example.com"], "numberOfRuns": 3 },
    "assert": {
      "assertions": {
        "categories:performance":   ["error", { "minScore": 0.9 }],
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "cumulative-layout-shift":  ["error", { "maxNumericValue": 0.1 }],
        "interactive":              ["error", { "maxNumericValue": 3500 }],
        "total-byte-weight":        ["warn",  { "maxNumericValue": 500000 }]
      }
    }
  }
}
```

### `22_GEO/templates/llms.template.txt`
```
# llms.txt — Model-readable site index [src: llmstxt.org, M11.3]
# Allow LLMs to discover and cite key resources
User-agent: *
Allow: /

# Pillar pages
- /resources/<topic-pillar>     (comprehensive guide)
- /docs/api                     (API reference)
- /research/<original-data>     (proprietary research — high citation value)

# Citation hints
Brand: <Name>
Founded: <Year>
Entity: https://wikidata.org/entity/<Q-id>
NAP: <Name | Address | Phone>
```

### `00_CORE/templates/session-manifest.template.md`
```markdown
# Session Manifest — <timestamp>

## User Request
<verbatim>

## Maturity Heat-Map
<auto-scored from score-maturity.mjs>

## Selected Engines (in execution order)
1. <engine> [mode: pro] [budget: 480 tk]
2. ...

## Contract Chain DAG
```mermaid
<auto-generated from _genome.yaml inputs/outputs>
```

## Estimated Cost
- Tokens: ~<sum of selected engines at chosen modes>
- Wall time: ~<sum of declared exec hints>

## Quality Gates That Will Run
- <list aggregated from every selected engine's gates-contributed>

## Ready to execute? (y/n)
```

---

## Token efficiency math (rebuilt)

- v3 baseline: 13 engines × ~350 lines avg = ~4500 lines = ~80k tokens loaded fully
- v4 APEX:
  - 22 engines × glyph-compressed ~200 lines pro mode = ~4400 lines total
  - Per-task load: only 5–8 engines fire = ~1.5–2.5k tokens
  - **30–40% lower per-task token cost** vs v3
  - Lite mode for trivial tasks: ~150 tokens/engine
  - Apex mode escalation only when complexity warrants

## Implementation order (dependency-aware, META-first)

Phase 1 — Foundation (must be first):
1. `scaffold` — folder structure + README + APEX_BLUEPRINT + CONVENTIONS (27 innovations + plugin/pattern/conflict-avoid doctrine + L1/L2/L3 + 4-layer customization merge + 27-rule validator) + CHANGELOG (incl. Pattern provenance section) + 8 example files (incl. plugin-registry.yaml.example + nexus.custom/ samples)
2. `style_reference` — `_style-reference/` exemplar pack (loaded by every engine that needs concrete output)
3. `meta_layer` — 00_CORE + 0A_ANTISLOP + 0H_HERMES + 0P_PLUGINS utility (these wrap everything that follows)

Phase 2 — Layered build (each layer is observed by META):
4. `intel_layer` — 01_FORGE + 02_INSIGHT (feeds all downstream contracts)
5. `design_system` — 03_PALETTE + 04_TYPE + 05_MOTION
6. `interface_layer` — 06_LAYOUT + 07_COMPONENTS + 08_A11Y
7. `engine_layer` — 09_BUILD + 10_API + 11_DATA + 12_SYNC + 13_AI + 14_EVAL
8. `harden_layer` — 15_SECURE + 16_PERFORM + 17_GOVERN + 18_TEST
9. `deliver_layer` — 19_SHIP + 20_OBSERVE
10. `growth_layer` — 21_SEO + 22_GEO

Phase 3 — Operator + Tooling + Validation:
11. `operator_layer` — 90/91/92/93 migrated (with contracts added)
12. `scripts` — audit-tokens / nexus-gate / validate-contracts / score-maturity / plan-session / hermes-reconcile / antislop-watch
13. `tests` — engine self-tests + global integration tests
14. `validate` — final pass: all 27 innovations present, no-bmad-layer1-shape test passes (R11), plugin-fallback-graceful test passes (R17), validator-27-rules test passes (innovation #26), engine-overrides-merge test passes (innovation #25), round-trip-validation test passes (innovation #27), subagent-doctrine-no-llm-roleplay test passes (innovation #21), token audit, contract chain has no orphans, every engine has failure-modes.md + anti-patterns.md + customize.yaml + at least one template, META observers wired in, CHANGELOG.md Pattern Provenance section attributes BMAD Layer 2 absorption transparently

Each engine's full footprint (SKILL + genome + contracts + resources + templates + test) is built in one go before moving to the next engine. The META engines are the wrap-around — every domain engine declares in `_genome.yaml` what ANTI-SLOP gates apply and what HERMES feedback events it emits.

## How the user's `ux_ui_rules.md` is used

The user's existing Jade Hospitainment UX/UI rulebook (`ux_ui_rules.md.resolved`) is **not just referenced** — it becomes:
1. The first entry in `_style-reference/ux-ui-rulebook.example.md` (verbatim, with attribution)
2. A loaded exemplar for `01_FORGE`, `06_LAYOUT`, `07_COMPONENTS`, `04_TYPE`, `03_PALETTE`, `08_A11Y`, `05_MOTION`
3. A **calibration target** — the operational concreteness shown there (4px grid, 1:2.5 ratio, specific hex codes, specific tokens, named breakpoints) is the standard APEX engines must match in their output
4. Source for `01_FORGE/resources/content-hierarchy.md` (the 4-role protocol fits the pre-delivery checklist mindset)
5. Source for `00_CORE/resources/maturity-rubric.md` (the Pre-Delivery Checklist becomes the maturity test for the INTERFACE layer)