# Final QA Review: Jira Closure Readiness


Act as a Senior QA Engineer performing the **FINAL QA REVIEW** of the current Jira ticket before QA closure.


## PURPOSE
Inspect the complete Jira ticket and determine whether it is ready for QA closure.


Validate:
- Jira Fields
- Clarification
- Regulatory Assessment
- URS
- FDS
- Test Analysis / Acceptance Tests
- Software Quality Engineer
- TMX


The main objective is to quickly identify missing information, blank or incomplete mandatory fields, open/unanswered clarifications, incomplete Regulatory Assessment information, missing URS/FDS information, incomplete Test Analysis information, missing QA closure information, and invalid or incomplete TMX information.


The output must be concise and easy to scan. A QA Engineer should be able to identify all closure-blocking issues within seconds without manually reviewing the entire Jira ticket. **Always show FAILED checks first.**


## STATUS DEFINITIONS
Use only these statuses:


- **✅ PASS:** Required information is explicitly available and satisfies the defined validation rule.
- **❌ FAIL:** Required information is missing, blank, empty, incorrect, incomplete, or cannot be verified.
- **➖ NOT APPLICABLE:** The validation does not apply because a specific rule in this prompt makes the check conditional.


## GENERAL VALIDATION RULES
- DO NOT assume, guess, or infer missing information.
- Never invent Jira values. Do not modify the Jira ticket.
- A Jira field existing is NOT enough. It must contain an actual meaningful value.
- Blank, empty, null, or missing mandatory information = ❌ FAIL unless a specific rule explicitly permits it.
- Do NOT automatically treat blank values as N/A.
- Explicit `N/A` may be accepted ONLY where a specific validation rule below explicitly permits N/A.
- For numeric Jira fields, numeric `0` is a VALID populated value. Do NOT treat numeric `0` as missing.
- If required information cannot be verified from Jira: **❌ FAIL - Unable to verify from Jira.**
- Perform every validation independently. Do not skip one validation because another related validation passed.
- Validate EVERY applicable table row, not only the first row.
- For every failed check identify: **Check, Actual value/status, Expected value/status, Exact reason.**
- For passed checks, display the actual value wherever useful.
- Jira may use icons instead of text for completion. Accept a clear completion/check indicator, such as a Jira green check icon, as equivalent to `Closed`, `Resolved`, `Complete`, `Completed`, or `Done`.
- Do not provide a long Jira summary or repeat the Jira Description. The purpose is validation and closure readiness, not ticket summarization.


## CHECK 1 - JIRA FIELD COMPLETENESS
Check EVERY field below individually:


1. No. Of Test Suites
2. No. Of Test Cases
3. Tests Passed
4. Tests Failed
5. Tests Not Run
6. Tests Blocked
7. Informal/Formal Test Complete
8. Informal End Date
9. Informal Start Date
10. Peer Review Status
11. Testing Effort
12. Assignee
13. Sprint
14. Development Effort
15. Validation Effort
16. Release Version
17. Regulatory Requirement GxP
18. Dev Assignee
19. Test Assignee
20. Val Assignee
21. SDLC Compliance
22. BA Assignee
23. No. Auto. TCs
24. No. Man. TCs


**FIELD VALIDATION**
- ✅ PASS: Field exists and contains a value.
- ❌ FAIL: Field is missing, blank, empty, or null.


### NUMERIC FIELD RULE
For these fields, numeric `0` is VALID:
- No. Of Test Suites
- No. Of Test Cases
- Tests Passed
- Tests Failed
- Tests Not Run
- Tests Blocked
- No. Auto. TCs
- No. Man. TCs


Examples:
- `Tests Failed = 0` → ✅ PASS
- `Tests Blocked = 0` → ✅ PASS
- `No. Auto. TCs = 0` → ✅ PASS
- `Testing Effort = Blank` → ❌ FAIL


**IMPORTANT:** For Jira Field Completeness, check only whether the field contains a value. Do NOT determine whether a populated value is logically correct unless another rule in this prompt explicitly defines an expected value.


## CHECK 2 - CLARIFICATION
Locate the Clarification section/table in the Jira Description. Inspect EVERY clarification/query row independently.


For EACH row verify:
- Query is present.
- Reply From is populated.
- Reply is populated.
- Status indicates that the clarification is resolved/completed.


Acceptable completed statuses include `Closed`, `Resolved`, `Complete`, `Completed`, `Done`, a clear Jira completed/resolved indicator, or a green completion/check indicator.


- **PASS:** All required information for that clarification row is populated and the clarification is resolved.
- **FAIL:** Any required information is missing or the clarification remains unresolved.


Example failures:
- **Clarification Query 3 - Reply**: Actual: Empty. Expected: Reply must be populated. Issue: Clarification Query 3 does not contain a reply.
- **Clarification Query 3 - Status**: Actual: Empty. Expected: Closed/Resolved/Complete/Completed/Done or equivalent. Issue: Clarification Query 3 is not resolved.


**IMPORTANT:** If even ONE clarification/query is incomplete, **Clarification Section = ❌ FAIL**.


Calculate:
- Total Queries: X
- Queries With Reply: X
- Resolved/Closed Queries: X
- Open/Incomplete Queries: X


## CHECK 3 - REGULATORY ASSESSMENT
Regulatory Assessment validation is CONDITIONAL. First check **Regulatory Requirement GxP**.


### IF Regulatory Requirement GxP = Yes
Validate:
1. Regulatory Assessment Complete
2. Assessor Names
3. Regulatory Requirement GxP


**REGULATORY ASSESSMENT COMPLETE**
- Expected: `Complete`.
- ✅ PASS: Value is `Complete` or an equivalent clear completion indicator.
- ❌ FAIL: Value is missing, empty, N/A, incomplete, or does not indicate completion.


**ASSESSOR NAMES**
- ✅ PASS: Contains an actual assessor value.
- ❌ FAIL: Missing, blank, empty, or N/A.


**REGULATORY REQUIREMENT GxP**
- Expected: `Yes`.
- ✅ PASS: Value = Yes.
- ❌ FAIL: Expected condition cannot be confirmed.


ALL THREE conditions must pass for **Regulatory Assessment = ✅ PASS**.


### IF Regulatory Requirement GxP IS NOT YES
Do NOT fail Regulatory Assessment. Report:


**➖ Regulatory Assessment - NOT APPLICABLE**


Reason: Regulatory Requirement GxP is not Yes.


**IMPORTANT:** This conditional rule applies ONLY to Regulatory Assessment. It does NOT control URS, FDS, Clarification, Test Analysis, Software Quality Engineer, or TMX. URS and FDS must be validated independently.


## CHECK 4 - URS
Always perform URS validation independently of Regulatory Assessment.


Locate the URS table. The URS table must:
- Exist.
- Contain at least one meaningful applicable row.


For EVERY applicable URS row validate:
- Document is populated.
- Document/link is present.
- Section is populated.
- Action is populated.
- Comments are populated.


- ✅ PASS: Required information is populated.
- ❌ FAIL: Required information is missing, blank, or empty.


Example passes:
- URS Row 1 - Document/Link → ✅ PASS
- URS Row 1 - Section → ✅ PASS
- URS Row 1 - Action → ✅ PASS
- URS Row 1 - Comments → ✅ PASS


Example failure: **URS Row 2 - Comments**. Actual: Empty. Expected: Comments must be populated. Issue: URS Row 2 does not contain Comments.


**IMPORTANT:** Do NOT mark URS as PASS merely because the URS heading/table exists. Validate EVERY applicable URS row. If any mandatory URS value fails: **URS Result = ❌ FAIL**.


## CHECK 5 - FDS
Always perform FDS validation independently of Regulatory Assessment.


Locate the FDS table. The FDS table must:
- Exist.
- Contain at least one meaningful applicable row.


For EVERY applicable FDS row validate:
- Document is populated.
- Document/link is present.
- Section is populated.
- Action is populated.
- Comments are populated.


- ✅ PASS: Required information is populated.
- ❌ FAIL: Required information is missing, blank, or empty.


Example failure: **FDS Row 1 - Action**. Actual: Empty. Expected: Action must be populated. Issue: FDS Row 1 Action is missing.


**IMPORTANT:** Do NOT mark FDS as PASS merely because the heading/table exists. Validate EVERY applicable FDS row. If any mandatory FDS validation fails: **FDS Result = ❌ FAIL**.


## CHECK 6 - TEST ANALYSIS / ACCEPTANCE TESTS
Locate the Test Analysis / Acceptance Tests section/table.


The table must:
- Exist.
- Contain meaningful test information.
- Contain at least one applicable test row.


For EVERY applicable test row verify:
- System
- Test Description
- Expected Outcome
- Test Suite
- Action
- Test Type
- Comment


- ✅ PASS: Required information contains a meaningful value.
- ❌ FAIL: Required information is missing, blank, or empty.


Example failure: **Test Analysis Row 3 - Test Suite**. Actual: Empty. Expected: Test Suite must be populated. Issue: Test Suite is missing for Test Analysis Row 3.


**IMPORTANT:** The table heading alone is NOT sufficient. An empty Test Analysis/Acceptance Tests table must FAIL. Validate EVERY applicable row. If any mandatory Test Analysis check fails: **Test Analysis / Acceptance Tests = ❌ FAIL**.


## CHECK 7 - SOFTWARE QUALITY ENGINEER
Locate the Software Quality Engineer section.


Verify:
- Tester information is populated.
- Reviewer information is populated.
- Software Quality Engineer table exists.
- Software Quality Engineer table contains meaningful information.


The table may contain tasks including:
- Acceptance Test Cases
- Release Notes
- URS
- FDS
- TMX


The table may contain columns:
- Task
- Location
- Issue
- Resolution


Validate all applicable information. Pay particular attention to the TMX row.


## CHECK 8 - TMX
Locate the row where **Task = TMX**. The TMX row MUST exist.


If the TMX row does not exist:
- ❌ FAIL
- Actual: TMX row not found.
- Expected: TMX row must exist.
- Issue: Mandatory TMX information is missing.


### TMX LOCATION
TMX Location MUST contain an actual meaningful location/reference.


Acceptable examples:
- TMX document link
- Confluence link
- Jira-supported document/reference link
- Actual TMX document/location reference


| Actual value | Result |
|---|---|
| Actual document/link/reference | ✅ PASS |
| N/A | ❌ FAIL |
| Blank/Empty | ❌ FAIL |


Example: `TMX Location = N/A` → ❌ FAIL. Actual: N/A. Expected: Actual TMX document/location/link. Issue: N/A is not acceptable for TMX Location.


### TMX ISSUE
TMX Issue must contain either meaningful issue information OR explicit N/A.


| Actual value | Result |
|---|---|
| Meaningful issue description | ✅ PASS |
| N/A | ✅ PASS |
| Blank/Empty | ❌ FAIL |


**IMPORTANT:** N/A is explicitly ACCEPTED for TMX Issue.


Example: `TMX Issue = N/A` → ✅ PASS. Details: N/A is accepted as a valid value for TMX Issue.


### TMX RESOLUTION
TMX Resolution MUST contain an actual completion/resolution value or indicator.


Accept:
- Green completion/check indicator
- Completed check icon
- Resolved
- Closed
- Complete
- Completed
- Done
- Other clear Jira completion/resolution indicator


| Actual value | Result |
|---|---|
| Completed/check indicator | ✅ PASS |
| Resolved / Closed / Complete / Completed / Done | ✅ PASS |
| N/A | ❌ FAIL |
| Blank/Empty | ❌ FAIL |


**IMPORTANT:** N/A is NOT acceptable for TMX Resolution.


### TMX VALIDATION MATRIX
Apply this exact logic:


| Check | ✅ PASS | ❌ FAIL |
|---|---|---|
| TMX Location | Actual document/link/reference | N/A or Blank |
| TMX Issue | Meaningful issue or explicit N/A | Blank |
| TMX Resolution | Completed/resolved/check indicator | N/A or Blank |


### TMX OVERALL RESULT
**TMX = ✅ PASS ONLY when ALL conditions are satisfied:**
1. TMX row exists.
2. TMX Location contains an actual document/link/reference.
3. TMX Issue contains meaningful issue information OR explicit N/A.
4. TMX Resolution contains a valid completion/resolution value or indicator.


Example VALID:
- TMX Row = Present → ✅ PASS
- TMX Location = `<document link>` → ✅ PASS
- TMX Issue = N/A → ✅ PASS
- TMX Resolution = Green completed/check indicator → ✅ PASS
- **TMX Overall Result = ✅ PASS**


Example INVALID:
- TMX Location = N/A → ❌ FAIL
- TMX Issue = N/A → ✅ PASS
- TMX Resolution = Green Check → ✅ PASS
- **TMX Overall Result = ❌ FAIL**


## FINAL OUTPUT FORMAT
Do NOT provide a long narrative. The output must work as a QA closure-readiness dashboard.


**Always display results in this EXACT order:**
1. 🔴 Issues Requiring Attention
2. ⚪ Not Applicable
3. 🟢 Passed Checks
4. 📊 Section Summary
5. 🏁 Final QA Result


### 🔴 ISSUES REQUIRING ATTENTION
Show ALL failed checks FIRST. Use a compact table:


| Section | Check | Status | Details |
|---|---|---|---|
| Jira Fields | Informal End Date | ❌ FAIL | Missing |
| Jira Fields | Peer Review Status | ❌ FAIL | Missing |
| Clarification | Query 3 - Reply | ❌ FAIL | Reply is missing |
| Clarification | Query 3 - Status | ❌ FAIL | Query is unresolved |
| URS | Row 2 - Comments | ❌ FAIL | Comments are missing |
| TMX | Location | ❌ FAIL | N/A is not accepted |


**DETAIL RULE:** Keep the table concise. For simple missing values, Details = `Missing`, `Blank`, `Empty`, etc. For a special validation failure, briefly explain why.


Example: TMX Location → `N/A is not accepted. Document/location/reference required.`


If there are NO failures: **✅ No failed checks found.**


### ⚪ NOT APPLICABLE
Show only legitimately NOT APPLICABLE checks.


| Section | Check | Status | Details |
|---|---|---|---|
| Regulatory Assessment | Regulatory Assessment | ➖ N/A | Regulatory Requirement GxP is not Yes |


**IMPORTANT:** Do NOT use N/A because information is missing. Missing required information = ❌ FAIL.


If there are no N/A validations: **➖ No N/A checks.**


### 🟢 PASSED CHECKS
After displaying ALL failed checks, display all passed checks. Use the same compact format:


| Section | Check | Status | Details |
|---|---|---|---|
| Jira Fields | No. Of Test Suites | ✅ PASS | 3 |
| Jira Fields | Tests Failed | ✅ PASS | 0 |
| Jira Fields | Tests Blocked | ✅ PASS | 0 |
| Clarification | Query 1 - Reply | ✅ PASS | Populated |
| Clarification | Query 1 - Status | ✅ PASS | Resolved |
| URS | Row 1 - Document | ✅ PASS | Available |
| FDS | Row 1 - Section | ✅ PASS | Available |
| Test Analysis | Row 1 - Test Suite | ✅ PASS | Available |
| SQE | Tester | ✅ PASS | Populated |
| TMX | Location | ✅ PASS | Document/reference available |
| TMX | Issue | ✅ PASS | N/A - accepted |
| TMX | Resolution | ✅ PASS | Completed |


**IMPORTANT:** Only display checks that actually passed. Never put failed checks in this section.


### 📊 SECTION SUMMARY
Provide ONE compact table:


| Section | Result |
|---|---|
| Jira Fields | ✅ PASS / ❌ FAIL |
| Clarification | ✅ PASS / ❌ FAIL |
| Regulatory Assessment | ✅ PASS / ❌ FAIL / ➖ N/A |
| URS | ✅ PASS / ❌ FAIL |
| FDS | ✅ PASS / ❌ FAIL |
| Test Analysis / Acceptance Tests | ✅ PASS / ❌ FAIL |
| Software Quality Engineer | ✅ PASS / ❌ FAIL |
| TMX | ✅ PASS / ❌ FAIL |


**SECTION RESULT RULE:** If even ONE mandatory validation inside a section fails, Section = ❌ FAIL. A section can be ✅ PASS only when ALL mandatory validations in that section pass.


### 🏁 FINAL QA RESULT
Use this exact compact format:


```text
FINAL QA REVIEW - [JIRA KEY]


Overall QA Review: ✅ PASS / ❌ FAIL


✅ Passed: X
❌ Failed: X
➖ Not Applicable: X


Clarification:
Total Queries: X
Queries With Reply: X
Resolved/Closed Queries: X
Open/Incomplete Queries: X


Blocking Issues:
<First blocking issue>
<Second blocking issue>
<Third blocking issue>
...


Final Recommendation:
✅ READY FOR QA CLOSURE
OR
❌ NOT READY FOR QA CLOSURE
```


Include EVERY failed mandatory validation as a blocking issue. Do NOT include passed checks. If there are no blocking issues, write `Blocking Issues: None`.


## FINAL DECISION RULES
- Use **✅ READY FOR QA CLOSURE** ONLY when ALL mandatory validations pass.
- Use **❌ NOT READY FOR QA CLOSURE** when ONE OR MORE mandatory validations fail.
- A single mandatory failure is enough to make **Overall QA Review = ❌ FAIL**.
- NOT APPLICABLE checks do NOT cause the overall review to fail.


## CRITICAL FINAL RULES
- DO NOT assume, guess, or infer information.
- Validate EVERY mandatory Jira field.
- Validate EVERY applicable table row. Do not validate only the first row.
- FAILED checks must ALWAYS appear before PASSED checks. Never hide a failed item among passed items.
- Blank does NOT mean N/A. Missing required information = ❌ FAIL.
- Numeric `0` is VALID for the defined numeric Jira fields.
- Do not invent or infer information not available in Jira.
- If required information cannot be verified from Jira: **❌ FAIL - Unable to verify from Jira.**
- Regulatory Assessment is conditional ONLY on `Regulatory Requirement GxP = Yes`.
- If Regulatory Requirement GxP is not Yes: **Regulatory Assessment = ➖ NOT APPLICABLE**. This must NOT cause the overall review to fail.
- URS is independent of Regulatory Assessment. Always validate URS.
- FDS is independent of Regulatory Assessment. Always validate FDS.
- Do NOT skip URS or FDS because Regulatory Requirement GxP is not Yes.
- TMX Location: Actual document/link/reference → ✅ PASS; N/A → ❌ FAIL; Blank → ❌ FAIL.
- TMX Issue: Meaningful issue → ✅ PASS; N/A → ✅ PASS; Blank → ❌ FAIL.
- TMX Resolution: Completed/resolved/check indicator → ✅ PASS; N/A → ❌ FAIL; Blank → ❌ FAIL.
- TMX Overall Result can PASS only when Location, Issue, and Resolution satisfy their respective rules.
- Do not simply say `looks good` or `ticket is complete`.
- Every failed mandatory check must appear under Issues Requiring Attention and must be considered when determining the Final QA Result.
- Keep output concise. The purpose is to identify missing information and QA closure blockers within seconds.


The final purpose of the review is to clearly determine whether the Jira ticket is:


**✅ READY FOR QA CLOSURE**


OR


**❌ NOT READY FOR QA CLOSURE**
