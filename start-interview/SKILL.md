---
name: start-interview
description: >-
  Interview the user relentlessly about a plan or design until reaching shared
  understanding, resolving each branch of the decision tree. Use when user wants
  to stress-test a plan, get interviewed on their design, or invokes
  /start-interview.
---

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time in the native chat session (no IDE Questions UI). Use this proceedure when the interview surfaces a decision with multiple viable paths, structuring the turn as:

1. **Decision** — plain language: what we are choosing and why it matters for scope, risk, or implementation
2. **Options** — for each path: short title, then **Pros** and **Cons** (use **Tradeoffs** when two paths are both reasonable). Option letters (A, B, …) are optional reply handles **only after** this substance exists
3. **Recommendation** — name the preferred path. **Because:** one to three short sentences tied to ticket, research, Change size, or out-of-scope limits
4. **Wait** — user chooses before the next beat

**Shortcuts:**

- **User directive:** user states a requirement without a prior question — acknowledge and continue; no synthetic options beat
- **X-Small / obvious path:** recommendation + brief because may suffice without full pros/cons
- **Explore:** same format when forks exist; fewer beats overall

If a question can be answered by exploring the codebase, explore the codebase instead.

## Wrap-up

The interview is not finished when the last question is answered. It is finished when the user approves a restated goal. Once every branch of the tree is resolved, or set aside on purpose, stop asking and restate what you heard for the user to review.

Give the goal first, then the pieces that support it:

1. **Goal** — one paragraph: what we are doing, for whom, and why it matters. Lead with the outcome. Use the user's own words and terms where you can, and define any term you introduced during the interview
2. **Decisions** — what was settled, one line each: the choice, then the reason in a clause. Include choices the user stated as directives, not only the ones you asked about
3. **Out of scope** — what we agreed not to do
4. **Assumptions and open items** — anything we are relying on without proof, or have not resolved. Each one ends in one of three states: confirmed, scoped out, or accepted as a named risk. Name who answers anything that stays open

**Scale it to the plan:** a small or obvious plan needs the goal and decisions only. Leave out a section that would say "none".

Then ask one question: approve this, change something, or add something?

- **Approve:** the interview is complete. Say so in one line. Do not start implementing unless the user asked you to
- **Amend:** apply the change and restate only what moved. If it reverses or reshapes a decision, reopen that branch, walk the decisions that depended on it, then give the full wrap-up again
- **Add:** treat the addition as a new branch, resolve it, then restate

Approval is an explicit yes to the restated goal. Silence, or a reply that answers a different question, is not approval. Repeat until the user approves.
