# Rovo QA Prompt Library

A collection of prompt templates for QA engineers working with Jira tickets and related requirements. The prompts are designed to help assess ticket readiness, understand requirements, plan evidence-based testing, and review QA closure readiness.

## Prompts

| File | Use it to |
|---|---|
| [Requirement_Overview.md](Requirement_Overview.md) | Explain a Jira ticket and its context in plain language before refinement, grooming, or review. |
| [Requirement_Anlyser.md](Requirement_Anlyser.md) | Analyze requirements, define evidence-based test scope, generate risk-based test scenarios, and build a traceability matrix. |
| [Ticket_Acceptance_Checklist.md](Ticket_Acceptance_Checklist.md) | Check whether a Jira ticket is ready for testing, including acceptance criteria, regulatory information, URS/FDS references, and required Jira fields. |
| [Peer_Review_Checklist.md](Peer_Review_Checklist.md) | Perform a final QA closure-readiness review covering Jira fields, clarifications, URS/FDS, test analysis, Software Quality Engineer information, and TMX. |

## Using the prompts

1. Choose the prompt that matches the task you are performing.
2. Use it in the Rovo/Jira context where the relevant ticket and, where needed, its linked requirements or documents are available.
3. Review the generated result against the cited source information. The prompts instruct the assistant not to invent missing requirements or modify the Jira ticket.

The prompts have different purposes: the readiness checklist is for starting testing, while the peer review checklist is for QA closure. The requirement overview is for understanding a ticket, and the requirement analyser is for test design and traceability.

## Notes

- These files are prompt templates; this repository does not document an application, installation process, or automated setup.
- Some prompts require access to Jira, Confluence, or linked documents to verify source content. Results should distinguish accessible evidence from information that could not be verified.
