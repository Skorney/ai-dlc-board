# AI-Driven Development Life Cycle: AI-DLC board and definitions

## Overview

The **AI-DLC Board** tracks User Stories (Specs) through Celayix's adoption of AWS's [AI-Driven Development Life Cycle (AI-DLC)](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) methodology.

AI-DLC organizes delivery into three phases, driven by a repeating loop: AI creates a plan, asks clarifying questions, humans make the critical decisions, then AI implements.

- **Inception** — determines *what* to build and *why* (requirements, user stories, application design, units of work, risk assessment).
- **Construction** — determines *how* to build it (component design, build & test strategy, quality assurance). This is the phase where the application code is generated and built.
- **Operations (future releases)** — deployment and monitoring (deployment automation, observability, production-readiness). *Not yet represented in the board flow — work leaves the board at* Ready for release *and is handed off to deployment manually for now.*

This board currently covers **Inception and Construction**, along with the readiness gate and the human-validation reviews surrounding them, visible from left to right.

![ai-dlc-board](images/ai-dlc-board.png)


## Column definitions

| Column | Purpose | Entry criteria | Exit criteria | Target time (approx.) |
| --- | --- | --- | --- | --- |
| **New** | A meaningful, standard, testable flow is defined — with minimal dependencies and sized to what would previously have taken ~1–1.5 weeks of work. | Scheduled for implementation in the current release. | Vision and Technical Environment documents ready. | — (backlog until scheduled) |
| **Vis/Tech docs ready** | Definition-of-Ready gate for Inception. The two AI-DLC input artifacts — the **Vision** doc and the **Technical Environment** doc — are written and reviewed. *(Vis/Tech = Vision + Technical Environment.)* | Both input docs drafted. | Both docs reviewed; open questions captured and ready for Inception to resolve. | ~2–4 hrs |
| **Inception** | "Mob Elaboration" — AI turns business intent into requirements, stories and units; the team validates proposals and resolves the open questions. | Vis/Tech docs ready. | Functional and non-functional requirements agreed; design questions and edge cases resolved. | ~2–4 hrs |
| **Construction** | "Mob Construction" — AI proposes logical architecture, domain models, code and tests; the team validates technical and architectural decisions in real time. | Requirements agreed. | Application code complete and tested by engineers; organizational coding standards met. | ~2–3 hrs |
| **UI/UX feedback** | Validation of the interface and experience. | Build is ready for review; UX flow works, and non-functional requirements (e.g. performance) are met. | UI/UX approved, or all requested changes recorded together in a single pass (not one by one). | ~3–4 hrs |
| **QA feedback** | Quality validation and testing. | UI/UX approved. | QA passed with no blocking defects, or all defects recorded together in a single pass (not one by one). | ~3–4 hrs |
| **Ready for release** | Validated and queued for deployment (Operations phase). | QA passed. | Deployed / live. | — |

## Tags (flags, not columns)

Anything in any column can stall, so these are tags — the card keeps its true phase. Together they answer one question: **if a card isn't moving, why?** Use at most one waiting-reason tag at a time, and remove it the moment the cause clears.

- **Blocked** *(red)* — cannot proceed due to an external factor (dependency, environment, third party). Pair with a short reason. *Next action: whoever owns the dependency.*
- **Needs clarification** *(blue)* — awaiting a human decision before work can continue. AI-DLC aims to minimize human-to-human friction, so this is a state to keep short and reduce over time — not a normal resting place. Kept separate from `Blocked` so the blocked metric stays meaningful and clarification turnaround can be tracked on its own. *Next action: the person who owes the answer.*
- **Review scheduled** *(amber)* — the card has reached a review column (UI/UX feedback or QA feedback) but the review has not happened yet; a session is booked (later today or the next day). Separates "waiting for a scheduled review" from work actively under review, so a card sitting idle before its meeting doesn't look stalled. Amber marks it as a tracked **inefficiency** — idle queue time waiting for a review slot; a build-up of amber cards signals a review-scheduling bottleneck to fix. *Next action: the booked review session.*

## How a User Story moves through the board

A User Story travels left to right, one column at a time. Each transition has a clear trigger:

1. **New → Vis/Tech docs ready** — the team commits to the User Story and prepares its two input artifacts (Vision + Technical Environment docs). When both are written and reviewed, the card advances.
2. **Vis/Tech docs ready → Inception** — the Definition-of-Ready gate is met. The card enters Mob Elaboration, where AI drafts requirements and raises its own clarifying questions; the team resolves these together with the open questions captured in the Vision doc.
3. **Inception → Construction** — requirements and stories are agreed and blocking questions resolved. The card enters Mob Construction, where AI proposes architecture, code and tests with the team validating technical decisions.
4. **Construction → UI/UX feedback** — code and tests are complete and meet standards. The build goes for human review of the interface and experience.
5. **UI/UX feedback → QA feedback** — UI/UX is approved (any change requests are handled first). The card moves to quality validation and testing.
6. **QA feedback → Ready for release** — QA passes with no blocking defects. The card is validated and queued for deployment (Operations).

**Tags can apply in any column without moving the card.** A card showing `Blocked` is held by an external factor but keeps its current phase; a card showing `Needs clarification` is awaiting a human decision (the normal AI-DLC loop); a card showing `Review scheduled` is waiting for a booked review session (tracked as an inefficiency). Clearing the tag lets it resume the flow above.

**Moving backwards** is allowed when a step surfaces a problem — e.g. QA feedback can send a card back to Construction. Backward moves are the signal to watch: frequent returns to an earlier column point to a gate that is passing work through too early.