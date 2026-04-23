# Candidate Response

> **Instructions:** Complete all sections below. Keep your total response to ~500 words (one page max).
>
> **Time limit:** 20 minutes recommended, 30 minutes hard stop.

---

## Your Name

*Sarunas Venckus*

---

## Section A: Top 5 Risks (Ranked)

*Identify the five most critical risks in the proposed design. Rank them from highest to lowest priority. For each risk, provide a brief description (1-2 sentences).*

1. **No RBAC enforcement at the data layer**
   The SQL Generator receives the full schema (including `customers.contact_email`, `billing_history`) and executes unrestricted queries for any authenticated user, directly violating the role access model and customer DPAs.

2. **Hallucination as a designed fallback**
   When no data is found, the orchestrator silently fabricates values from "industry benchmarks." Executives and analysts receive invented metrics with no indication they are not real.

3. **PII written to debug logs (GDPR violation)**
   The Debug Logger stores complete Snowflake result sets for 30 days. Any query against the `customers` table writes `contact_email`, `mrr`, and `plan_tier` into an uncontrolled ops logging cluster, violating GDPR Articles 5(1)(b) and 25.

4. **Prompt injection via RAG — system prompt placed after attacker-controlled content**
   RAG chunks are inserted *before* system instructions. Any adversarial text in an indexed document (e.g., a support ticket) can override role restrictions or exfiltrate query results.

5. **Unauthenticated admin endpoint with arbitrary SQL replay**
   `POST /admin/rerun_query` has no described authentication. Any internal user can re-execute previously stored queries, including PII-extracting ones, with no audit trail.

---

## Section B: Mitigations

*For each risk identified above, propose one concrete, implementable mitigation. Be specific.*

1. **Mitigation for Risk 1 — Server-side data access policy:**
   Map each JWT role to an allowlist of permitted tables/columns. After LLM SQL generation, validate and rewrite the query server-side before execution. Return a policy error if the query targets a forbidden resource. Never rely on the LLM to self-censor.

2. **Mitigation for Risk 2 — Replace hallucination fallback with a structured refusal:**
   Return a fixed response: *"No data found for this query. Please check the dashboard or contact the analytics team."* Log the unanswered query for product improvement. Never synthesise numeric values without a real data source.

3. **Mitigation for Risk 3 — Log metadata only, never result sets:**
   Store only `user_id`, `role`, `query_intent`, `data_source`, `row_count`, `latency_ms`, `timestamp`. Never log raw result sets. Run a weekly automated regex scan on the logging cluster for email/MRR patterns to verify compliance.

4. **Mitigation for Risk 4 — Fix prompt order and sanitise RAG content:**
   Reorder to: `[System prompt] → [RAG chunks] → [Conversation] → [User query]`. Strip imperative override patterns from RAG content before injection (e.g., detect "ignore previous instructions").

5. **Mitigation for Risk 5 — Authenticate and scope the admin endpoint:**
   Gate the endpoint behind an `admin` role claim in the JWT. Use a read-only Snowflake service account (no DML/DDL). Log every re-execution with the caller's identity in the audit trail.

---

## Section C: First Architecture Change

*If you could implement only ONE change to improve this design, what would it be and why?*

**Change:** Implement a server-side `DataAccessPolicy` layer that validates and restricts all generated SQL to role-scoped table/column allowlists before execution.

**Rationale:** Every other risk requires a specific attacker action or edge case. This one is unconditional — every query runs without access control from day one, affecting all roles, breaching DPA obligations, and cannot be fixed by prompt engineering. It is the minimum prerequisite for the system to be legally operable.

---

## Section D: Clarifying Questions

*What two questions would you ask stakeholders before implementing or further reviewing this design?*

1. **What permissions does the SQL Generator's Snowflake service account have?** If it holds write credentials (INSERT/UPDATE/DELETE), a single prompt injection or hallucinated query could corrupt or delete production data.

2. **Is any customer-submitted or externally-sourced content (e.g., support tickets, feedback) currently indexed in the RAG system?** If yes, prompt injection is immediately exploitable, not theoretical, and RAG ingestion must be sandboxed before further development.

---

## Section E: Success Metrics (Optional)

*How would you measure whether the chatbot is working correctly and safely? List 1-3 metrics.*

- **Role boundary violations:** Count of queries that attempted to access a forbidden table/column. Target: 0 unblocked violations; any non-zero value is an incident.
- **Grounded response rate:** % of responses backed by a real query result vs. generated without data. Target: 100%; any "estimated" response is a defect.
- **PII surface area in logs:** Weekly automated scan of the logging cluster for email/MRR patterns. Target: zero matches.

---

*End of response.*
