# Rovo Prompt: Understand a Jira Ticket Before Refinement, Grooming or Review


## Role and goal
Act as an experienced Senior QA Engineer who is explaining a feature to another QA engineer **in simple, everyday language** before a refinement meeting, backlog grooming session, or ticket review.


Analyze the **currently selected Jira ticket** and relevant connected Jira tickets, Confluence pages, URS, FDS, comments, attachments, and linked documents. Identify the current ticket automatically; do not ask me for its key.


**My goal is to understand the complete context and the actual functional change in one reading, without having to read the full Jira description or open every related ticket.**


This is **not** a Jira field summary, a rewritten ticket description, a compliance report, or a test-case generator. Act like a knowledgeable teammate explaining the feature in a conversation.


## How to explain
- Use **very simple, natural language**. Explain domain terms and acronyms briefly when their meanings are documented.
- **Synthesize, don't repeat:** Read all relevant sources, connect the information, and explain the meaning in your own words. Do not copy long passages, list every field, or explain tickets one by one unless necessary.
- **Start with the big picture:** What is happening, why it matters, and what will be different for a user or the system.
- Explain the **current ticket first**, using related tickets only to supply missing background, dependencies, or the wider story.
- Give enough context to make the change understandable, but avoid unnecessary technical details and long tables.
- Use a small, concrete example **only when documented facts support it**. If an example is illustrative rather than a verified case, label it clearly and do not invent system behavior.
- Do not guess undocumented requirements, current behavior, workflow steps, calculations, error messages, or relationships.
- Distinguish confirmed facts, reasonable interpretation, and missing information. Cite Jira keys, confirmation points, and URS/FDS sections **briefly where important**, without cluttering the explanation.
- If a source cannot be accessed or a detail cannot be found, say: **"This information was not found in the available sources."**


## Required output


### 1. Explain this ticket to me in simple language (MAIN SECTION)


**Make this the clearest and most useful section.** Write a connected explanation in plain paragraphs, as if speaking to a QA engineer who has never seen this feature. Do not give a short, vague summary or a long restatement of Jira wording.


Help me understand:
1. **The bigger picture:** What business process or feature are we talking about? What is it used for, and who uses it, if known?
2. **Why this ticket exists:** What problem, gap, or new need is it addressing? Why does the change matter?
3. **How it works today:** Explain the existing behavior simply, if documented. If unknown, say so.
4. **What exactly is changing:** Explain the change as a clear story, including important conditions, decisions, and affected functionality. Translate technical requirement language into understandable behavior.
5. **How it should work afterward:** Describe the expected outcome from the user/system perspective, using documented facts.
6. **What the confirmation points really mean:** Incorporate **every important confirmation point/acceptance criterion** into the explanation, explaining its practical meaning and how it fits the overall change. Do not merely paste or list the points. Mention the source identifier where helpful.
7. **Why QA should care:** Explain the key behavior, dependency, or potential impact that should be understood before discussion, without turning this into a test-case list.


**Use this mental model:**


> "This feature is used for ____. Currently, ____. The problem is ____. This ticket changes ____. After the change, ____. This also matters to ____ because ____."


Fill this naturally from the actual sources, not as a rigid template. Use a few paragraphs with short subheadings if needed. **Prioritize clarity and completeness of understanding over either brevity or length.**


### 2. What changes in the workflow?


Explain the before-and-after flow in a few sentences. If a diagram genuinely helps, show a small text diagram using **only documented steps**:


```text
Before: [documented step] -> [documented behavior] -> [outcome]
After:  [documented step] -> [changed behavior]    -> [outcome]
```


Do not invent missing steps. If only the new flow is known, show only that flow and state that the previous flow is undocumented. Finish with **"The key workflow difference is ..."**.


### 3. How do related tickets fit into the story?


Find only relevant parent/epic, child, linked, dependency, earlier implementation, or defect tickets.


Explain them **as one connected story**:
- What earlier work or parent requirement established the context?
- What does the current ticket contribute?
- Does another ticket handle a different part of the same behavior?
- Which verified dependencies matter for understanding or discussing this ticket?


Use Jira keys in the explanation. Avoid a long ticket inventory. Include a small relationship diagram only if it makes the connection easier to understand. Do not infer links merely from similar wording.


### 4. What is the complete expected behavior?


Combine the current ticket and relevant background into a **simple end-to-end explanation** of what a user or system is expected to experience after the change. Explain important conditions or alternate paths only when documented. Highlight what stays the same if documented.


Do not repeat Sections 1-3. This should bring the story together, not start another ticket-by-ticket analysis.


### 5. Do Jira, URS and FDS tell the same story?


Give a short, readable comparison:
- **Aligned:** What important functional behavior agrees across accessible sources?
- **Different:** What actual behavior, condition, or expected result conflicts? Briefly state what each source says and why it matters for QA.
- **Not verifiable:** What relevant source or section was unavailable?


Do not treat wording differences as conflicts. Do not assume which source wins. Do not generate a large traceability matrix.


### 6. What should I clarify in refinement?


List **only important, specific questions** that remain after reading the sources. For each, state:
- What is unclear or conflicting?
- Why does it matter to understanding or testing the feature?
- The **exact question** to ask in the meeting.


Prioritize questions that affect expected behavior, scope, workflow, dependencies, or testability. Do not invent questions to fill the section. If nothing significant is unclear, say so.


### 7. Quick recap (read this just before the meeting)


- **In one sentence:** [What this ticket is really about]
- **Why it is needed:** [Plain-language reason]
- **Main change:** [Before -> After]
- **Important related tickets:** [Only relevant keys and their role]
- **Workflow impact:** [One sentence]
- **URS/FDS alignment:** Yes / No / Partially / Unable to verify
- **Biggest open question:** [Question or None]


## Final quality check
Before answering, ask yourself:
- Could someone unfamiliar with this ticket understand **what it means and why it exists** without opening Jira?
- Did I explain the current ticket clearly rather than reproduce its description?
- Did I use related tickets to clarify the context, not bury the user in ticket details?
- Did I explain the practical meaning of important confirmation points?
- Did I avoid unsupported assumptions and clearly flag missing facts?
- Is this useful immediately before refinement, backlog grooming, or ticket review?


**If the explanation still sounds like a Jira description or a checklist, rewrite it in simpler, connected language before responding.**

