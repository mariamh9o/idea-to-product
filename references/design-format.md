# Design Format

Use this template when writing `design.md` in Phase 3.

---

## File Template

```markdown
# Technical Design: [Feature Name]

## 1. Architectural Overview

[Describe the high-level solution in 2–4 paragraphs:]
- How it fits into the existing system (new service? new module? extension of existing component?)
- What the primary request/data flow is
- What new components are introduced and why
- What existing components are modified

## 2. Data Flow Diagram

[Use Mermaid.js. Choose the most appropriate diagram type:]

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Service
    participant Repository
    participant DB

    Client->>Controller: POST /api/resource {body}
    Controller->>Service: createResource(dto)
    Service->>Repository: save(entity)
    Repository->>DB: INSERT ...
    DB-->>Repository: savedEntity
    Repository-->>Service: savedEntity
    Service-->>Controller: ResourceResponse
    Controller-->>Client: 201 Created {body}
```

For complex state: use `stateDiagram-v2`.
For component relationships: use `classDiagram`.
For deployment/infra: use `graph TD`.

## 3. Component & Interface Definitions

[Define every new or significantly modified component. Be specific about signatures.]

### [ComponentName]
**Type:** Service / Repository / Controller / Middleware / Utility / etc.
**Location:** `src/path/to/component.ts`
**Purpose:** [One sentence]
**Dependencies:** [ComponentA, ComponentB]

```typescript
// TypeScript example — adapt to project language
interface IComponentName {
  methodOne(param: InputType): Promise<OutputType>;
  methodTwo(id: string): Promise<Entity | null>;
}

interface InputType {
  field1: string;
  field2: number;
}
```

[Repeat for each component]

## 4. API Endpoint Definitions

[Document every new or modified API endpoint.]

### POST /api/v1/[resource]
- **Purpose:** [Brief description]
- **Auth required:** Yes — Bearer JWT / No
- **Request Body:**
  ```json
  {
    "field1": "string (required, max 255 chars)",
    "field2": "number (required, 1–5)",
    "field3": "string (optional)"
  }
  ```
- **Success Response — 201 Created:**
  ```json
  {
    "id": "uuid",
    "field1": "string",
    "createdAt": "ISO8601 timestamp"
  }
  ```
- **Error Responses:**
  - `400 Bad Request` — validation failed; body: `{ "error": "field2 must be between 1 and 5" }`
  - `401 Unauthorized` — missing or invalid token
  - `409 Conflict` — [when a duplicate or conflict exists]

### GET /api/v1/[resource]/:id
[...]

## 5. Database / Storage Schema

[Provide DDL, ORM models, or document schemas as appropriate to the stack.]

```sql
-- PostgreSQL example
CREATE TABLE resources (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  field1      VARCHAR(255) NOT NULL,
  field2      SMALLINT NOT NULL CHECK (field2 BETWEEN 1 AND 5),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_resources_user_id ON resources(user_id);
CREATE UNIQUE INDEX idx_resources_user_product ON resources(user_id, product_id);
```

[Migrations: note whether a migration file must be created alongside the DDL]

## 6. Security Considerations

| Risk | Attack Vector | Mitigation |
|------|--------------|------------|
| SQL Injection | Malicious input in query parameters | Use parameterized queries / ORM exclusively; never string-interpolate into SQL |
| XSS | User-controlled data rendered in HTML | Escape all output; use Content-Security-Policy header |
| Broken Authentication | Token forgery / reuse | Validate JWT signature and expiry on every protected route; reject expired tokens |
| Broken Access Control | IDOR via guessable IDs | Use UUIDs; verify resource ownership before returning/modifying |
| Mass Assignment | Extra fields in request body | Use DTOs with explicit allowlists; never pass raw request body to DB layer |
| Sensitive Data Exposure | Leaked PII / secrets in logs or responses | Never log sensitive fields; exclude password hashes from API responses |
| Rate Limiting | Brute force / abuse | Apply rate limiting middleware to auth and write endpoints |
| [Domain-specific risk] | [How it could be exploited] | [Specific mitigation] |

## 7. Test Strategy

| Layer | What to Cover | Framework / Tool | Location |
|-------|--------------|-----------------|----------|
| Unit | All business logic in Service layer; validation rules; edge cases | jest / pytest / go test | `src/[module]/__tests__/` |
| Integration | Every API endpoint (happy path + error cases); DB interactions | supertest / httpx / testcontainers | `test/integration/` |
| E2E | Primary user flows end-to-end | Playwright / Cypress | `test/e2e/` |

**Critical paths that must have tests:**
- [List the 3–5 most critical behaviors that absolutely must not regress]
```

---

## Section-by-Section Guidance

### Section 1 — Architectural Overview
- Name every new component introduced
- Explain how it connects to existing code (not just what it does)
- Call out any trade-offs made (e.g., "chose a separate service over embedding in X because Y")

### Section 2 — Data Flow Diagram
- The diagram must cover the primary user-facing flow end-to-end
- Include error paths if they involve significant branching (e.g., auth failure redirects)
- Use actual component names from Section 3, not generic labels

### Section 3 — Component Definitions
- Every component named in the diagram must be defined here
- Signatures must be complete: parameter types, return types, async/sync
- For non-TypeScript projects: adapt to the language (Python type hints, Go interfaces, Java interfaces, etc.)
- Include constructor dependencies so the developer knows what to inject

### Section 4 — API Contracts
- Every field in the request/response must have its type and constraints documented
- All possible HTTP error codes must be listed with the condition that triggers them
- For paginated endpoints: document the pagination parameters and response envelope

### Section 5 — Schema
- Include indexes for foreign keys and frequently queried columns
- Specify constraints (NOT NULL, CHECK, UNIQUE) explicitly
- Note any migrations required

### Section 6 — Security
- Cover the OWASP Top 10 categories relevant to the feature
- Mitigations must be specific and actionable — not "validate input" but "use Zod schema X to reject requests that don't match"
- If the feature involves payments, auth, or PII: add a dedicated paragraph

### Section 7 — Test Strategy
- Be specific about what the unit tests validate, not just "test the service"
- Integration tests must exercise the database or external dependencies, not just mocks
- Identify the 3–5 most critical paths that must not regress

---

## Quality Checklist

- [ ] Every component in the data flow diagram is defined in Section 3
- [ ] Every API endpoint in the requirements has a contract in Section 4
- [ ] All DB tables introduced are in Section 5 with indexes
- [ ] Each row of the security table has a concrete, specific mitigation
- [ ] Test strategy names specific behaviors to test, not just layers
- [ ] Design does not contradict existing codebase patterns or conventions
- [ ] No "TBD" or "to be determined" anywhere — all decisions are made
