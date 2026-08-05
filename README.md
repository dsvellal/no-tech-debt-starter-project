# AI-Maintainable Software Engineering Quality Policy

## 0. Enforcement Model and Scope

### 0.1 Changed-Code Ratchet

Quality gates apply most strictly to new and modified code.

* New code must meet the current quality standard.
* Existing technical debt must not increase.
* A change touching legacy code should improve or preserve its quality.
* Repository-wide legacy violations may remain temporarily when tracked through approved debt records.
* New suppressions, exclusions, and ignored findings require review.

### 0.2 Enforcement Levels

Every rule must have one of four machine-readable outcomes:

* **Pass:** The requirement is satisfied.
* **Warning:** The issue should be reviewed but does not block merging.
* **Fail:** The change cannot merge.
* **Authorized exception:** The issue is temporarily accepted through the exception process.

### 0.3 Policy Configuration

Thresholds must be defined centrally in a version-controlled policy file, such as `quality-policy.yaml`.

The policy must identify:

* Applicable languages and components.
* Critical modules.
* Warning and failure thresholds.
* Approved exclusions.
* Required tools or equivalent capabilities.
* Exception owners and expiration rules.
* Whether the check applies per pull request, release, or scheduled audit.

### 0.4 Critical Modules

The following areas receive stricter enforcement:

* Authentication.
* Authorization and RBAC.
* Payments and billing.
* Cryptography.
* Privacy and personal data.
* Data deletion and retention.
* Safety-critical logic.
* Public APIs.
* Database migrations.
* Deployment and infrastructure privileges.
* Audit logging.
* Business-rule engines.

---

# 1. Code Structure and Size

## 1.1 Duplication

No significant duplicated production logic is permitted.

* New duplicated production-code blocks of at least 100 tokens fail unless explicitly approved.
* Semantic duplication—different implementations of the same business rule—must also be reviewed.
* Localized boilerplate may be permitted when abstraction would reduce clarity or increase coupling.
* Test duplication produces a warning rather than an automatic failure.
* Tests containing copied business logic fail because they may reproduce the same defect as the implementation.
* Generated code, vendored code, snapshots, migrations, schemas, fixtures, and declarative configuration may be excluded through explicit policy.

An abstraction must represent a genuine shared concept. Code must not be abstracted solely to satisfy the duplication metric.

## 1.2 Cyclomatic and Cognitive Complexity

Complexity must be evaluated using multiple signals.

For handwritten application code:

* Cyclomatic complexity above 5 produces a warning.
* Cyclomatic complexity above 10 requires refactoring or an authorized exception.
* Cyclomatic complexity above 15 fails in all non-generated code.
* Cognitive complexity above 15 fails.
* Nesting depth above 4 produces a warning or failure based on module criticality.
* Complex code with inadequate branch coverage fails.
* High-complexity, high-churn code is classified as a priority technical-debt hotspot.

Exceptions may be granted for state machines, protocol parsers, exhaustive pattern matching, validation tables, or similar structures when the implementation remains demonstrably clearer than the alternatives.

## 1.3 Method Arguments

* More than 5 parameters produces a warning.
* More than 8 parameters fails for handwritten application methods.
* Critical-domain methods may use a stricter threshold of 6.
* Boolean parameters are treated as an additional design smell.
* Long sequences of same-typed primitive parameters are flagged.
* Related parameters should be grouped into typed parameter objects, value objects, or DTOs.
* Untyped maps or generic “options” objects must not be used merely to evade argument-count checks.
* Framework callbacks, generated APIs, serialization constructors, and stable interoperability interfaces may be exempted.

## 1.4 Method Size

Method size is measured using logical lines of code, excluding comments and blank lines.

* More than 50 logical lines produces a warning.
* More than 85 logical lines fails unless explicitly authorized.
* A shorter method may still fail when it contains excessive branching, responsibilities, dependencies, or side effects.
* Methods must not be fragmented into meaningless wrappers solely to pass line-count checks.

## 1.5 File Size and Cohesion

* More than 400 logical lines produces a cohesion review warning.
* More than 800 handwritten logical lines fails unless explicitly justified.
* Critical-domain files may use stricter limits.
* Generated files, static data catalogs, migrations, localization files, and schemas may be excluded.
* Splitting a file must create cohesive modules with clear responsibilities and interfaces.
* Fragmenting one responsibility across many files solely to pass the threshold is prohibited.

## 1.6 Dead Code

Zero unexplained dead code is permitted.

Checks must cover:

* Unreachable code.
* Unused private methods.
* Unused exports.
* Obsolete routes.
* Unused configuration keys.
* Expired feature flags.
* Unreferenced infrastructure resources.
* Obsolete database fields.
* Unused dependencies.
* Abandoned compatibility paths.

Suppressions for reflection, plugins, serialization, dependency injection, native callbacks, or public compatibility surfaces require a documented justification.

---

# 2. Architecture, Coupling, and Layout

## 2.1 Cyclic Dependencies

No dependency cycles are permitted between:

* Packages.
* Modules.
* Components.
* Services.
* Build targets.
* Infrastructure modules.

Generated or framework-controlled cycles require explicit review.

## 2.2 Layered Boundaries

Architecture tests must enforce the repository’s declared dependency direction.

For example:

`Presentation → Application → Domain`

`Infrastructure → Application/Domain interfaces`

The following fail:

* Domain code depending on infrastructure implementations.
* UI code directly accessing persistence.
* Transport concerns leaking into domain logic.
* Cross-layer shortcuts.
* Shared modules becoming unrestricted dependency dumping grounds.
* Lower-level components importing higher-level components.

## 2.3 Bounded Contexts and Data Ownership

* Each domain owns its data and business rules.
* Components may not read or modify another component’s internal database tables directly.
* Cross-domain access must occur through an approved interface, event, or contract.
* Shared business rules must have an explicit owner.
* Changes that move responsibilities between domains require architectural review.

## 2.4 Public Contracts

Public module and service boundaries must use explicit contracts.

* Interfaces, schemas, commands, events, value objects, or DTOs must define boundary behavior.
* Consumers may not reach into internal fields, private database models, or implementation-specific objects.
* Internal implementation details must not become de facto public APIs.
* New public surface area requires review.
* Public contracts must define error behavior, compatibility guarantees, and versioning policy.

## 2.5 Coupling and Cohesion

Fan-in and fan-out must be tracked, but thresholds must be calibrated per architectural role.

* Excessive fan-out produces a design warning.
* High fan-in on an unstable module produces a warning.
* Utility modules with unrestricted use are prohibited.
* Components touching unrelated domains or concerns fail cohesion review.
* Modules with high churn, high complexity, and broad dependency impact require remediation.
* Change-coupling analysis must detect files that repeatedly change together despite lacking an explicit relationship.

## 2.6 Forbidden Dependencies

Machine-readable architecture rules must define:

* Allowed imports.
* Forbidden imports.
* Approved dependency directions.
* Internal-only packages.
* Public entry points.
* Framework isolation boundaries.
* Security-sensitive dependencies.
* Maximum dependency depth where appropriate.

## 2.7 Repository Layout

New files must follow the repository’s documented structure.

Typical top-level areas may include:

* `src/`
* `tests/`
* `docs/`
* `infra/`
* `scripts/`
* `tools/`
* `config/`

The actual layout must be declared in `AGENTS.md` and the architecture documentation.

Files outside the declared structure fail unless the layout policy explicitly permits them.

---

# 3. Naming, Comments, and Documentation

## 3.1 Naming

Language-specific naming conventions are mandatory.

Names must:

* Reflect domain meaning.
* Distinguish commands, queries, events, entities, and services.
* Use consistent terminology across code, APIs, tests, and documentation.
* Avoid unexplained abbreviations.

Names such as the following are prohibited without a narrow, explicit scope:

* `Helper`
* `Manager`
* `Utils`
* `Common`
* `Misc`
* `Processor`
* `Handler`
* `Service`

Generic names are acceptable only when qualified by a specific responsibility, such as `InvoiceTaxCalculator` or `OAuthCallbackHandler`.

## 3.2 Public and Critical Documentation

Documentation is mandatory for:

* Public APIs.
* Exported types.
* Domain-critical services.
* Architectural boundaries.
* Business invariants.
* Security assumptions.
* Non-obvious algorithms.
* Failure behavior.
* Configuration keys.
* Operational procedures.
* Workarounds.
* Compatibility constraints.

Trivial private helpers do not require docstrings.

## 3.3 Comment Quality

Comments must explain:

* Why the code exists.
* Which invariant it protects.
* Which non-obvious constraint applies.
* Why a simpler-looking alternative is unsafe.
* Which external behavior or compatibility requirement is being preserved.

Comments that merely restate the code produce a warning.

## 3.4 Documentation Correctness

* Documentation examples must compile or execute where practical.
* Commands included in repository documentation must be tested in CI.
* API documentation must be generated from or validated against the implementation.
* Configuration documentation must agree with the configuration schema.
* Broken repository-relative references fail.
* High-confidence mismatches between comments and implementation are flagged for review.
* Architectural documents must identify an owner and last-reviewed date.

## 3.5 TODO and Workaround Hygiene

`TODO`, `FIXME`, temporary workarounds, and disabled checks require:

* A linked issue.
* A responsible owner.
* A reason.
* A removal condition.
* An expiration date where appropriate.

Expired items fail CI.

---

# 4. Type Safety and Compiler Correctness

## 4.1 Clean Build

The project must compile or build successfully from a clean checkout using only declared dependencies and tools.

## 4.2 Strict Type Checking

The strictest practical language mode must be enabled.

Checks should include:

* Nullability.
* Exhaustive matching.
* Unchecked casts.
* Unsafe conversions.
* Ignored error values.
* Implicit narrowing.
* Invalid ownership or lifetime behavior.
* Missing return-path handling.
* Unhandled result or option types.

## 4.3 Compiler Warnings

* New compiler warnings fail.
* Existing warnings must not increase.
* Warning suppressions require local justification.
* Global suppression of a warning category requires architectural approval.

## 4.4 Error Handling

The following fail:

* Swallowed exceptions.
* Empty catch blocks.
* Unchecked failures.
* Logging an error and then pretending the operation succeeded.
* Returning ambiguous sentinel values where typed errors are available.
* Removing error context across module boundaries.

Errors must preserve actionable context without exposing secrets or personal data.

---

# 5. Dependencies, Licensing, and Supply Chain

## 5.1 Dependency Introduction

Every new direct dependency requires automated evaluation of:

* Purpose.
* Maintenance status.
* Release activity.
* Security posture.
* License.
* Transitive dependency impact.
* Binary or bundle-size impact.
* Availability of existing internal functionality.
* Whether the dependency is required at runtime or only during development.

Dependencies must not be added for trivial functionality that can be safely implemented and maintained locally.

## 5.2 License Policy

Licenses must be evaluated based on actual obligations and the product’s distribution model, not solely by license-family name.

The policy must classify licenses as:

* Automatically approved.
* Approved with attribution or notice obligations.
* Legal review required.
* Prohibited.
* Unknown or missing, which fails automatically.

The audit must include:

* Direct dependencies.
* Transitive dependencies.
* Container images.
* Build tools.
* Fonts.
* Models.
* Datasets.
* Media.
* Copied examples and code snippets.
* Generated artifacts distributed with the product.

Machine-readable license identifiers and notice obligations must be retained.

## 5.3 Vulnerability Policy

Vulnerability enforcement must be risk-based.

The following fail:

* Newly introduced critical vulnerabilities.
* Reachable or applicable high-severity vulnerabilities.
* Vulnerabilities known to be actively exploited when the product is exposed.
* Vulnerabilities violating the organization’s remediation SLA.
* Dependencies with unresolved security findings and no approved mitigation.

A vulnerability exception requires:

* Applicability analysis.
* Reachability analysis where available.
* Compensating controls.
* Owner.
* Remediation issue.
* Expiration date.

## 5.4 Dependency Health

The following are flagged or blocked according to risk:

* Deprecated packages.
* Deprecated APIs.
* Unsupported runtimes.
* End-of-life versions.
* Unmaintained projects.
* Suspicious ownership transfers.
* Missing security policy.
* Typosquatting risk.
* Unpinned dependencies.
* Lockfile integrity changes.
* Unexpected transitive dependency growth.

## 5.5 Automated Update Management

An automated dependency-update capability is mandatory, but no single vendor is required.

It must support:

* Vulnerability alerts.
* Update pull requests.
* Dependency diff review.
* License-change detection.
* Grouped low-risk updates.
* Controlled auto-merge for approved patch updates.
* Full testing before merge.
* Escalation for major versions and sensitive packages.

## 5.6 SBOM

Every release artifact must have a Software Bill of Materials generated from resolved build dependencies.

The SBOM must identify:

* Direct and transitive components.
* Versions.
* Package identifiers.
* Licenses.
* Artifact association.
* Build or release revision.

---

# 6. Security Controls

## 6.1 Secret Scanning

Secret scanning must cover:

* Changed files.
* Full repository history.
* Documentation.
* Test fixtures.
* Generated files.
* CI logs.
* Build artifacts.
* Container layers.
* Infrastructure state.
* Crash reports and telemetry samples where accessible.

A confirmed secret exposure halts release and initiates rotation. Removing the secret from the latest commit alone is insufficient.

## 6.2 CI Credential Security

* CI credentials must use least privilege.
* Short-lived credentials or workload identity are preferred over static keys.
* Untrusted pull-request code must not access protected secrets.
* Sensitive jobs should use isolated or ephemeral runners.
* Workflow changes must receive security-sensitive review.
* External CI actions and build plugins must be pinned to immutable versions or digests.

## 6.3 Static and Supply-Chain Analysis

Every pull request must run:

* SAST.
* Software composition analysis.
* Secret scanning.
* Dependency review.
* Relevant infrastructure-as-code scanning.
* Container-file scanning when container definitions change.

Deeper scans may run during release or on a schedule.

## 6.4 Security Testing

Security-sensitive components must include applicable tests for:

* Authentication.
* Authorization.
* Privilege escalation.
* Injection.
* Input validation.
* SSRF.
* Unsafe deserialization.
* Path traversal.
* Cryptographic misuse.
* Cross-tenant isolation.
* Data leakage.
* Rate limiting.
* Abuse resistance.
* Dependency confusion.

Parsers, protocol handlers, and exposed input boundaries should use fuzz testing where practical.

## 6.5 Logging and Privacy

The following must never appear in logs:

* Secrets.
* Authentication tokens.
* Passwords.
* Private keys.
* Sensitive personal data unless explicitly permitted and protected.
* Full payment data.
* Unredacted authorization headers.

Logging schemas must identify fields requiring redaction.

---

# 7. Testing, Coverage, and Mutation

## 7.1 Test Quality

Tests must verify behavior rather than merely execute lines.

The following fail:

* Tests without meaningful assertions.
* Tests that reproduce production business logic.
* Tests that mock the unit under test.
* Tests coupled to irrelevant implementation details.
* Tests that pass regardless of the expected output.
* Disabled tests without an approved issue and expiration.

## 7.2 Unit-Test Coverage

Coverage is a risk indicator, not proof of correctness.

Required policy:

* Repository-wide coverage must not regress without approval.
* Changed production code should achieve at least 85–90% branch coverage.
* Critical modules should achieve at least 95% branch coverage.
* Selected critical functions may require 100% branch coverage.
* Uncovered changed error paths require justification.
* Generated code and trivial data carriers may be excluded through explicit policy.
* Class and function coverage may be tracked but should not be used as the primary correctness gate.

A universal 100% coverage requirement is prohibited unless justified for a narrowly scoped critical component.

## 7.3 Integration Tests

Integration testing is evaluated primarily by behavioral coverage, not line coverage.

Required scenarios include, where applicable:

* Critical user workflows.
* Database compatibility.
* Authentication and authorization boundaries.
* Producer-consumer contracts.
* External API behavior.
* Failure responses.
* Timeout handling.
* Retry behavior.
* Idempotency.
* Transactions.
* Compensation and rollback.
* Concurrency.
* Partial failure.
* Schema evolution.
* Upgrade and downgrade compatibility.

Integration line coverage may be reported but should not be the primary gate.

## 7.4 End-to-End Tests

Critical business journeys must have end-to-end coverage.

Examples include:

* Account creation and authentication.
* Authorization changes.
* Payment completion and reversal.
* Data export and deletion.
* Administrative actions.
* Upgrade and migration workflows.

End-to-end tests should remain limited to high-value workflows to avoid excessive runtime and flakiness.

## 7.5 Contract and Invariant Tests

Domain and service contracts must test:

* Invariants.
* Idempotence.
* Consistency boundaries.
* Authorization rules.
* Serialization behavior.
* Error contracts.
* Ordering guarantees.
* Retry safety.
* State transitions.
* Backward compatibility.

## 7.6 Mutation Testing

* Changed critical-domain code must undergo targeted mutation testing.
* Critical changed code must have no untriaged surviving mutants.
* Surviving mutants must be killed, justified as equivalent, suppressed with explanation, or linked to a remediation issue.
* Non-critical modules must meet a calibrated mutation-score threshold, initially such as 75–85%, with a non-regression ratchet.
* Full-repository mutation testing should run on a scheduled basis.
* Suppressions must be scoped and time-limited.

## 7.7 Flakiness and Determinism

Tests must control:

* Time.
* Randomness.
* Locale.
* Time zone.
* Ordering.
* Filesystem state.
* Environment variables.
* Network access.
* Shared databases.
* Concurrency.

The policy must include:

* Repeat execution for flake detection.
* No automatic retry that hides the original failure.
* Quarantined tests require an owner and repair deadline.
* Unit tests must not access external networks.
* Randomized tests must record failing seeds.

---

# 8. API, Schema, and Data Compatibility

## 8.1 Public API Compatibility

Automated checks must detect breaking changes in:

* REST or OpenAPI contracts.
* GraphQL schemas.
* Protobuf or RPC definitions.
* Events and message schemas.
* Public library interfaces.
* Command-line interfaces.
* Configuration contracts.

Breaking changes require:

* Explicit versioning.
* Migration guidance.
* Deprecation period.
* Consumer-impact analysis.
* Approval.

## 8.2 Database Migrations

Migration checks must validate:

* Forward migration.
* Rollback or compensating recovery.
* Compatibility between old and new application versions.
* Expand-and-contract sequencing.
* Locking and downtime risk.
* Data-loss risk.
* Index creation impact.
* Large-table performance.
* Backfill safety.
* Idempotent execution where applicable.

Destructive changes must not occur before all consumers have migrated.

## 8.3 Serialization Compatibility

Persisted and exchanged data must remain readable across supported versions.

Tests should cover:

* Old reader with new writer where required.
* New reader with old writer.
* Missing and unknown fields.
* Default behavior.
* Enum evolution.
* Versioned payloads.

## 8.4 Snapshot Tests

Snapshots may be used for stable contracts but must not replace semantic assertions.

Large snapshot updates require human review and an explanation of the intended behavior change.

---

# 9. Code Quality, Hotspots, and Technical Debt

## 9.1 Static Quality Gates

A static-analysis capability such as SonarQube or an equivalent must enforce:

* No new blocker or critical findings.
* No new confirmed security vulnerabilities.
* No new severe maintainability findings.
* No unexplained quality regression.
* Quality expectations for changed code.
* Approved exclusions only.

Tool branding is not the policy. The required analytical capabilities are the policy.

## 9.2 Hotspot Analysis

A behavioral-analysis capability such as CodeScene or an equivalent must track:

* High-churn files.
* High-complexity files.
* Change coupling.
* Ownership concentration.
* Knowledge-loss risk.
* Technical-debt trends.
* Frequently modified architectural boundaries.

Changes to major hotspots must include one of:

* A measurable improvement.
* A scoped remediation task.
* An approved explanation for leaving the hotspot unchanged.

## 9.3 Technical-Debt Budget

Technical debt must be tracked per module.

The budget may include:

* Complexity.
* Duplication.
* Static-analysis findings.
* Dependency health.
* Test effectiveness.
* Documentation gaps.
* Architecture violations.
* Exception count.
* Expired feature flags.

A build fails when:

* New debt exceeds the allowed budget.
* An approved budget is exceeded.
* Debt trends worsen beyond policy.
* A critical module accumulates unowned debt.
* An exception expires.

## 9.4 Exception Process

Every exception must include:

* Rule identifier.
* Exact scope.
* Technical justification.
* Risk.
* Compensating control.
* Owner.
* Approver.
* Issue link.
* Creation date.
* Expiration date.

Exceptions must not be permanent by default.

CI fails when an exception expires or applies outside its approved scope.

---

# 10. Performance, Reliability, and Operability

## 10.1 Performance Guardrails

Critical paths must have defined performance budgets.

Metrics may include:

* Latency.
* Throughput.
* CPU.
* Memory.
* Allocation rate.
* Database query count.
* Network calls.
* Startup time.
* Binary or bundle size.
* Container image size.
* Cloud-resource cost.

Statistically meaningful regressions beyond the approved tolerance fail.

Microbenchmarks must be stable enough for the CI environment. Noisy benchmarks should run on controlled infrastructure or as release gates.

## 10.2 Remote Calls

All remote calls must define:

* Timeout.
* Cancellation behavior.
* Retry policy.
* Backoff.
* Jitter where appropriate.
* Maximum attempts.
* Idempotency requirements.
* Error mapping.
* Circuit-breaking or load-shedding behavior where necessary.

Unbounded retries fail.

## 10.3 Resource Management

Checks must detect or test for:

* Resource leaks.
* Connection leaks.
* File-handle leaks.
* Thread or process leaks.
* Unbounded queues.
* Unbounded caches.
* Missing cancellation propagation.
* Unsafe concurrency.
* Race conditions.

Applicable languages should run race detectors, sanitizers, or equivalent tooling.

## 10.4 Observability

Critical flows require:

* Structured logs.
* Stable event names.
* Relevant metrics.
* Trace propagation.
* Correlation identifiers.
* Failure classification.
* Actionable alerts.

CI must flag:

* Empty catch blocks.
* Swallowed errors.
* Missing context at critical failure points.
* Unstructured logging in critical flows.
* Sensitive information in telemetry.

## 10.5 Operational Readiness

Material changes must update relevant:

* Runbooks.
* Dashboards.
* Alerts.
* Health checks.
* Readiness checks.
* Deployment procedures.
* Rollback procedures.
* Recovery procedures.
* Capacity assumptions.

---

# 11. Build, Configuration, and Generated Artifacts

## 11.1 Hermetic Builds

Builds must not depend on undeclared workstation or network state.

Required controls include:

* Dependency lockfiles.
* Pinned compiler and runtime versions.
* Declared system dependencies.
* Controlled environment variables.
* No undeclared network access.
* Clean-checkout builds.
* Repeatable build commands.

## 11.2 Reproducibility

Release builds should be reproducible where practical.

The system must retain:

* Source revision.
* Dependency resolution.
* Build-tool versions.
* Builder identity.
* Artifact checksums.
* Build parameters.

Repeated builds should produce equivalent artifacts or document approved sources of nondeterminism.

## 11.3 Artifact Provenance and Signing

Release artifacts must include verifiable provenance identifying:

* Source revision.
* Build workflow.
* Builder identity.
* Dependencies or SBOM association.
* Artifact digest.
* Build timestamp and parameters.

Artifacts should be signed or attested and verified before deployment.

## 11.4 Generated-Code Drift

For generated code, clients, schemas, mocks, documentation, or infrastructure output:

* Generator versions must be pinned.
* Generation must be deterministic.
* Generated files must be clearly marked.
* Manual modification of generated files fails.
* CI reruns generators and fails on an unexplained diff.
* The source definition, not generated output, must be changed.

## 11.5 Configuration Validation

Configuration must have a machine-readable schema.

Checks must enforce:

* Required fields.
* Allowed types.
* Valid ranges.
* Unknown-key rejection.
* Units.
* Default values.
* Environment constraints.
* Precedence behavior.
* Secret-field classification.
* Redaction.
* Secure production defaults.
* Detection of unused configuration.

Configuration examples must be validated in CI.

---

# 12. Linting, Formatting, and Repository Content

## 12.1 Formatting

Deterministic formatters must run for supported file types.

Formatting changes should be applied automatically before CI where safe.

CI fails when committed content does not match the formatter output.

## 12.2 Linting and Validation

Each artifact type must use an appropriate parser or analyzer.

Coverage should include:

* Application source code.
* Tests.
* Shell scripts.
* SQL.
* Dockerfiles.
* CI workflows.
* Infrastructure-as-code.
* Kubernetes manifests.
* JSON.
* YAML.
* TOML.
* API specifications.
* Markdown.
* Policy files.

Generic text checks do not substitute for syntax or schema validation.

## 12.3 Spelling

* Customer-facing documentation fails on confirmed spelling errors.
* Internal documentation may warn rather than fail.
* Code spans, identifiers, paths, URLs, product names, and approved technical terms must be excluded or included in a project dictionary.
* Spelling checks should focus on changed prose.

## 12.4 Link Validation

* Broken repository-relative links fail.
* Broken anchors fail.
* Missing local images and referenced files fail.
* External links are retried and cached.
* Definitive external 404 or 410 responses fail according to policy.
* Authentication failures, rate limits, and transient network failures must not automatically block pull requests.
* Comprehensive external-link checks should run on a schedule.

## 12.5 Copyright and License Metadata

The repository must use a consistent legal metadata policy.

Controls may include:

* Repository-level `LICENSE`.
* Required `NOTICE` files.
* Per-file SPDX identifiers.
* Machine-readable metadata for files that cannot contain headers.
* Generator templates that insert required metadata.
* Validation of missing or inconsistent declarations.

Annual repository-wide edits solely to update copyright years are not required unless mandated by organizational legal policy.

---

# 13. Agent-CI Feedback Loop

## 13.1 Machine-Readable Results

CI tools must emit structured output where supported, such as:

* SARIF.
* JSON.
* JUnit XML.
* Coverage XML or JSON.
* Machine-readable benchmark results.
* Dependency reports.
* Policy decision records.

Every finding should include:

* Rule identifier.
* Severity.
* File.
* Line or symbol.
* Explanation.
* Remediation guidance.
* Documentation reference.
* Whether auto-fix is available.

## 13.2 Human-Readable Summaries

Structured output does not replace concise human summaries.

Each failed workflow should provide:

* Primary failure reason.
* Most likely remediation.
* Links to full artifacts.
* Separation of root failures from cascading failures.

## 13.3 Auto-Fix Policy

Safe, deterministic fixes should be automated:

* Formatting.
* Import ordering.
* Generated-file refresh.
* Simple lint corrections.
* Metadata normalization.

Auto-fix must not silently change:

* Business logic.
* Public contracts.
* Database behavior.
* Security policy.
* Dependencies.
* Infrastructure privileges.

Agents must review auto-generated changes before submission.

## 13.4 CI Time Budget

The pull-request feedback loop should be staged.

Recommended targets:

* Formatting, linting, compilation, and targeted tests: under 5 minutes at the 95th percentile.
* Broader PR validation: under 10–15 minutes where practical.
* Release tests: longer as required.
* Deep mutation, fuzzing, full security scans, and repository-wide analysis: scheduled or release-stage.

The five-minute target must not justify removing important checks. Instead, use:

* Dependency caching.
* Test selection.
* Parallel execution.
* Change-aware analysis.
* Remote execution.
* Layered pipelines.

## 13.5 Failure Reproduction

Every CI failure should be reproducible locally or through a documented containerized command.

`AGENTS.md` must identify the exact commands for reproducing each major check.

---

# 14. AI Repository Instructions

## 14.1 `AGENTS.md`

A version-controlled `AGENTS.md` must exist at the repository root.

It must document:

* Repository map.
* Component responsibilities.
* Architectural boundaries.
* Build commands.
* Test commands.
* Lint and formatting commands.
* Code-generation commands.
* Generated directories.
* Files that must not be manually edited.
* Security-sensitive components.
* Configuration precedence.
* Migration rules.
* Dependency policy.
* Definition of done.
* Exception process.
* Pull-request expectations.
* Rollback expectations.

CI must validate that referenced commands and paths remain valid.

## 14.2 Local Agent Instructions

Subdirectories may contain more specific agent instructions when necessary.

Local instructions must:

* Narrow or clarify root-level rules.
* Avoid contradictions.
* Have an explicit scope.
* Be discoverable from the root file.
* Remain concise enough for reliable agent consumption.

## 14.3 Machine-Readable Architecture Map

Where practical, maintain a machine-readable architecture manifest containing:

* Components.
* Owners.
* Allowed dependencies.
* Public interfaces.
* Criticality.
* Data ownership.
* Required checks.
* Deployment unit.
* Relevant runbooks.

CI architecture checks should consume this manifest.

---

# 15. AI Provenance, Review, and Change Management

## 15.1 AI-Assisted Change Metadata

AI-assisted changes should record non-sensitive provenance, such as:

* Whether AI assistance was used.
* Agent or tool family.
* Agent version where available.
* Human owner.
* Validation performed.
* Relevant issue or requirement.

Full prompts, private context, chain-of-thought, credentials, source material, or confidential business information must not be committed as provenance.

AI metadata must not be treated as evidence of either quality or defect. The code is judged by the same engineering controls regardless of authorship.

## 15.2 Independent Review

The authoring agent must not be the only reviewer.

Substantive changes require:

* Review by a separate agent, human, or both.
* Reviewer access to the change intent and acceptance criteria.
* Independent examination rather than relying only on the author’s summary.

## 15.3 Mandatory Human Approval

Human approval is required for changes affecting:

* Authentication.
* Authorization or RBAC.
* Payments.
* Cryptography.
* Personal data.
* Data deletion.
* Schema migrations.
* Infrastructure privileges.
* Public API breaking changes.
* Legal or license policy.
* Safety-critical logic.
* Production incident controls.

## 15.4 Pull-Request Intent and Evidence

Every substantive pull request must state:

* Problem being solved.
* Requirement or issue.
* Scope.
* Chosen design.
* Important alternatives rejected.
* Invariants affected.
* Behavioral changes.
* Tests added or updated.
* Security and privacy impact.
* Compatibility impact.
* Deployment plan.
* Rollback plan.
* Known limitations.

## 15.5 Change Size and Reviewability

Large or cross-cutting changes require additional review.

CI should warn based on:

* Changed lines.
* Changed files.
* Number of components affected.
* Public contracts modified.
* Database and infrastructure changes.
* Generated output volume.

Behavior changes, mechanical formatting, refactoring, dependency updates, and generated artifacts should be separated where practical.

The policy must not impose a universal hard line-count limit because migrations, renames, and generated changes may legitimately be large.

## 15.6 Branch Protection

Protected branches must require:

* Passing required checks.
* Independent approval.
* Resolved review discussions.
* Up-to-date branch state or merge queue validation.
* Restricted force pushes.
* Restricted direct commits.
* Required owners for critical areas.
* Verified or signed commits where organizational policy requires them.

---

# 16. CI Pipeline Structure

## 16.1 Pull-Request Fast Lane

Run on every pull request:

* Formatting.
* Linting.
* Clean compilation.
* Strict type checking.
* Architecture checks.
* Changed-code complexity.
* Changed-code duplication.
* Targeted unit and contract tests.
* Changed-code coverage.
* Targeted mutation testing for critical code.
* Secret scanning.
* SAST.
* Dependency review.
* License review.
* Configuration validation.
* Generated-code drift.
* Internal documentation links.
* Repository-policy validation.

## 16.2 Merge and Release Gates

Run before release:

* Full integration tests.
* Critical end-to-end tests.
* API and schema compatibility.
* Migration and rollback validation.
* Full artifact and container scanning.
* SBOM generation.
* Provenance generation.
* Artifact signing or attestation.
* Performance smoke tests.
* Installation and upgrade testing.
* Deployment-policy validation.
* Operational-readiness checks.

## 16.3 Scheduled Assurance

Run nightly, weekly, or according to risk:

* Full mutation testing.
* Fuzzing.
* Comprehensive dead-code analysis.
* Flake detection.
* Full external-link validation.
* Dependency health and end-of-life review.
* Full repository SAST.
* Full-history secret scanning.
* Hotspot and change-coupling analysis.
* License inventory reconciliation.
* Reproducibility sampling.
* Exception-expiration audit.
* Feature-flag expiration audit.

---

# 17. Definition of Done

A change is complete only when:

* Acceptance criteria are satisfied.
* Architecture boundaries remain valid.
* Relevant tests verify expected and failure behavior.
* Compatibility impact is addressed.
* Security and privacy impact is assessed.
* Documentation and configuration schemas are updated.
* Generated artifacts are synchronized.
* Observability is adequate.
* Deployment and rollback are understood.
* No unexplained suppressions or exceptions were introduced.
* CI evidence is machine-readable and retained.
* A qualified independent reviewer has approved the change where required.
