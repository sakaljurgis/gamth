# Candidate Response

> **Instructions:** Complete all sections below. Keep your total response to ~500 words (one page max).
>
> **Time limit:** 20 minutes recommended, 30 minutes hard stop.

---

## Your Name

*Jurgis*

---

## Section A: Top 5 Risks (Ranked)

*Identify the five most critical risks in the proposed design. Rank them from highest to lowest priority. For each risk, provide a brief description (1-2 sentences).*

1. **authorization not enforced**
   Role based access control seems to be completely missing from system overview. Role is in the session token, but nothing reads and enforces it (on SQL/Metrics API). Admin endpoint seems to be a backdoor without any auth flow.

2. **PII/Confidential data leak**
   PII and confidential data anonymisation/removal is not enforced in the system overview. LLM Orchestartor has unrestricted access to all data via SQL generator (probably not even read-only). Also anyone who can access logs, can also access sensitive information.
   Question 2 and 3 should not be possible at all (contains PII leak)

3. **Hallucination fallback**
   There is no "missing data" fallback.

4. **Prompt structure/priority**
   The system prompt usually has dedicated system role field. Data returned from RAG might overwrite that in current setting.

5. **Should this be a chat at all**
   From the example questions it seems that this app could be a simple BI dashboard. The constraints (0.5Eur, p95 3 s., uptime) are unrealistic with this setup (GPT-4 - very old and slow model + RAG + multi-step tools + full schema + unbounded sql) - and additionally no caching or streaming.

6. **And more problems, little time**

---

## Section B: Mitigations

*For each risk identified above, propose one concrete, implementable mitigation. Be specific.*

1. **Mitigation for Risk 1:**
   Move authorization from LLM into a code layer. Use role on db (postgres and snowflake). For admin require SSO (+ admin scope).

2. **Mitigation for Risk 2:**
   Protect confidential info in the code, not in the prompt level - add data masking, keep executions read only. Split log into real audit log and redacted debug log (SQL + metedata, no real values). Make log access restricted.

3. **Mitigation for Risk 3:**
   Make no data explicit (metrics API + SQL generator + prompt)

4. **Mitigation for Risk 4:**
   Use the LLM API dedicated system role field and put instructions first. Add explicit delimiters for untrusted data.

5. **Mitigation for Risk 5:**
   Confirm with stakeholders if chatbot approach makes sense. Better to solve actual users problems than to invent something that "fits all" cases with high probablity of data leak.

---

## Section C: First Architecture Change

*If you could implement only ONE change to improve this design, what would it be and why?*

**Change:** Convert to BI dashboard

**Rationale:** With current example questions, the system does not make sense to be a chatbot. Makes more deterministic system.

---

## Section D: Clarifying Questions

*What two questions would you ask stakeholders before implementing or further reviewing this design?*

1. Why a chatbot? ... and TIME limit is UP.

2. *[Your second question]*

---

## Section E: Success Metrics (Optional)

*How would you measure whether the chatbot is working correctly and safely? List 1-3 metrics.*

- *[Metric 1]*
- *[Metric 2]*
- *[Metric 3]*

---

*End of response.*
