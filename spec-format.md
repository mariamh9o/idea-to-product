# Requirements Format (EARS)

Use this template when writing `requirements.md` in Phase 2.

---

## File Template

```markdown
# Requirements: [Feature Name]

## Introduction

[Paragraph 1: What problem does this solve? What is the user pain point or business need?]

[Paragraph 2: Who is the primary user/actor? What is their context?]

[Paragraph 3: What does success look like? What is the measurable impact?]

---

## Requirements

### Requirement 1
**User Story:** As a [role], I want [feature], so that [benefit].

**Acceptance Criteria:**
1. WHEN [event/trigger], THEN the system SHALL [expected behavior].
2. IF [precondition], THEN the system SHALL [behavior].
3. WHEN [event] AND [condition], THEN the system SHALL [behavior].
4. WHERE [context/subsystem], the system SHALL [constraint].
5. IF [error condition], THEN the system SHALL [error handling behavior].

### Requirement 2
**User Story:** As a [role], I want [feature], so that [benefit].

**Acceptance Criteria:**
1. WHEN ...
...
```

---

## EARS Keywords Reference

| Keyword | Meaning | Example |
|---------|---------|---------|
| `WHEN` | Event-driven: triggered by an action or state change | `WHEN the user submits the form, THEN the system SHALL validate all fields` |
| `IF` | Conditional: applies only under a specific state | `IF the user is not authenticated, THEN the system SHALL return 401` |
| `WHILE` | Continuous: applies as long as a condition holds | `WHILE the upload is in progress, the system SHALL display a progress indicator` |
| `WHERE` | Feature-scoped: applies in a particular subsystem or context | `WHERE the API is rate-limited, the system SHALL return 429 with a Retry-After header` |
| `SHALL` | Mandatory requirement (use for acceptance criteria) | — |
| `SHOULD` | Recommended but not mandatory | — |
| `MAY` | Optional capability | — |

---

## Coverage Checklist

Every `requirements.md` must cover all of the following before Phase 2 is complete:

### Functional Coverage
- [ ] All primary user actions are represented as user stories
- [ ] Each user story has a clear, measurable benefit
- [ ] The happy path (expected usage) is fully specified

### Error & Edge Case Coverage
- [ ] Invalid / malformed input is handled
- [ ] Missing required data is handled
- [ ] Service / network failures are handled
- [ ] Empty state (no data, first run) is handled
- [ ] Maximum / boundary values are specified where relevant
- [ ] Concurrent access is addressed if applicable

### Security Coverage
- [ ] Unauthenticated access attempts are covered
- [ ] Unauthorized access (correct auth, wrong permissions) is covered
- [ ] Input injection scenarios are addressed
- [ ] Sensitive data exposure is addressed

### Quality
- [ ] Every acceptance criterion is independently testable (you can write a pass/fail test for it)
- [ ] No acceptance criterion uses vague language ("should be fast", "looks good")
- [ ] Numeric thresholds are explicit where performance matters ("response time SHALL be under 200ms")

---

## Example: Abbreviated Product Review System

```markdown
# Requirements: Product Review System

## Introduction

Users cannot currently share feedback on products they have purchased. This creates a gap in social proof that reduces conversion for new visitors...

[...]

---

## Requirements

### Requirement 1
**User Story:** As a logged-in customer, I want to submit a star rating and written review for a product I purchased, so that I can share my experience with other shoppers.

**Acceptance Criteria:**
1. WHEN a logged-in user navigates to a product page for an order they have completed, THEN the system SHALL display a "Write a Review" button.
2. WHEN the user submits a rating between 1 and 5 and a comment up to 500 characters, THEN the system SHALL save the review and display it on the product page within 5 seconds.
3. IF the comment exceeds 500 characters, THEN the system SHALL reject the submission and display an inline error message indicating the character limit.
4. IF the user is not authenticated, THEN the system SHALL redirect them to the login page and return them to the review form after successful login.
5. WHEN a user attempts to submit a second review for the same product, THEN the system SHALL replace their existing review rather than create a duplicate.

### Requirement 2
**User Story:** As a site visitor, I want to see aggregated ratings and individual reviews on each product page, so that I can make informed purchasing decisions.

**Acceptance Criteria:**
1. WHEN a user visits a product page, THEN the system SHALL display the average star rating and the total review count.
2. WHERE no reviews exist for a product, the system SHALL display "No reviews yet. Be the first!" rather than a zero-star rating.
3. WHEN the page loads, THEN the system SHALL display reviews sorted by most recent first, paginated at 10 per page.
```
