# User Stories: [Project or feature name]

| Field | Value |
| --- | --- |
| Source BRD | `01-brd.md` version [x] |
| Release / sprint scope | [Which FRs are included] |
| Author | [Name] |
| Date | [YYYY-MM-DD] |

## Stories

### US-001: [Short title]

**As a** [user group], **I want** [capability], **so that** [benefit].

| Field | Value |
| --- | --- |
| Traces to | FR-…, BR-… |
| Screens | SCR-… |
| Priority | Must / Should / Could |
| Estimate | [Points, after refinement] |
| Business rules | RULE-… |
| Relevant NFRs | NFR-… |

**Acceptance criteria**

```gherkin
Scenario: [Main path]
  Given [context]
  When [action]
  Then [outcome]

Scenario: [Alternative path]
  Given …
  When …
  Then …

Scenario: [Validation or failure]
  Given …
  When …
  Then …
```

**Notes and open questions:** [`[OPEN]` items]

---

## Coverage

| Requirement | Stories | Status |
| --- | --- | --- |
| FR-001 | US-001, US-002 | Covered |

## Gaps

- FRs without stories: […]
- Stories without an FR: […]
