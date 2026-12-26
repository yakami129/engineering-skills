# Spec format

Default location: follow the target repository's spec convention (see [COVERAGE.md §11](COVERAGE.md#11-repository-spec-artifact)) or fall back to `docs/exec-plans/YYYY-MM-DD-<slug>.md` (see [Step 1](SKILL.md#step-1-set-up-and-align-expectations) and [Step 6](SKILL.md#step-6-write-the-spec) of [SKILL.md](SKILL.md)). Adapt the structure to the subject (or condense into the four-part Why / What / How / How to Verify layout in [COVERAGE.md §11](COVERAGE.md#11-repository-spec-artifact)): drop sections that don't apply and add ones it needs. Write each section only to the depth implementation needs; use glossary terms as defined and link ADRs rather than repeating their reasoning. Keep the body focused on design, boundaries, and flow—using short paragraphs, diagrams, responsibility tables, and minimal conceptual skeletons (typically ≤15 lines)—and move detailed reference material such as full function signatures, cross-language API matrices, long schemas/DDLs, exhaustive enumerations, or file-by-file migration lists into an optional `## Appendix` section at the end.

```markdown
# [Feature name] SPEC

## 1. Background and goals
- Context
- Product or business goals

## 2. Scope
### 2.1 In scope
### 2.2 Out of scope

## 3. Users and scenarios
- Typical roles
- Key scenarios (user stories)

## 4. Flow and information architecture
- High-level flow or step description
- Important states and transitions
- Main pages or modules and how they relate

## 5. Data and interfaces
- Core entities and fields (only to the depth implementation or design needs)
- External dependencies and integration interfaces

## 6. Technical approach overview
- Architecture and boundaries
- Key technical decisions and their reasons (link ADRs where they exist)
- Constraints and assumptions

## 7. UI/UX requirements
- Key screens and interactions
- Information hierarchy and feedback
- Accessibility, responsive, or localisation constraints (if applicable)

## 8. States, errors, and edge cases
- Common errors and how they are handled
- Grey states (partial success, pending, manual intervention)
- Expected behaviour under extreme load or input

## 9. Non-functional requirements
- Performance and capacity
- Security and permissions
- Scalability and operability

## 10. Risks, trade-offs, and open questions
- Known risks and mitigations
- Trade-offs made and why
- Open questions (clearly marked)

## 11. Acceptance criteria and examples
- Hierarchical verification checklist (every leaf judgeable as pass/fail, naming verification commands)
- Representative scenarios
- Acceptance criteria table (assign a stable ID such as `AC-01` to each independently testable promise; keep on rename, do not reuse deleted IDs):

| ID | Starting state & action | Observable outcome | Test boundary & command | Gaps / substitute limits |
| --- | --- | --- | --- | --- |
| AC-01 | Precondition and trigger | Pass/fail observable result | Unit / integration / E2E boundary and command | None, or limits of any substitute |

## Appendix (optional)
- Detailed interface/signature matrices, long schemas/DDLs, exhaustive enumerations, file-by-file migration tables, and glossary/ADR drafts
```
