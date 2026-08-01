# AI-Assisted Task Assignment — Feature Spec

Status: **Proposal / not yet built**
Scope: recommend the best assignee for a new task, grounded in GitHub work history and real availability, with AI assisting only at the edges.

---

## 1. Goal

When a user creates a task on a project, the system recommends **who should do it** and **why** — ranked by two independent signals:

1. **Expertise** — who has actually worked on the relevant code (GitHub commit + PR history on the linked repo).
2. **Availability** — who has capacity now, derived from the tasks already assigned to them and the free time-gaps in their calendar.

The AI does **not** decide the assignee. It assists with the soft parts (mapping a free-text task to code areas, writing the human-readable justification). The ranking itself is a deterministic, auditable scoring function.

---

## 2. User flow

1. User opens "New task", selects a **project** (which is linked to a public GitHub repo), and writes a **summary** + **description**.
2. On submit (or a "Suggest assignee" button), the system:
   - maps the task text → likely code areas/files in the repo,
   - finds contributors to those areas from GitHub history,
   - maps those GitHub identities to Wayve members,
   - scores each candidate by expertise, then re-orders by availability,
   - returns a ranked list with a short reason per person, plus **reference names** ("who did similar work here").
3. User picks an assignee (the top suggestion is pre-selected but overridable) and saves.

---

## 3. Data sources

| Signal | Source | Notes |
|---|---|---|
| Task → code area mapping | AI (task text → likely paths/modules) | The one place AI is load-bearing. Falls back to keyword match against paths / commit messages / PR titles. |
| Expertise | GitHub API on `projects.github_owner/github_repo` | `git blame` / contributor stats per path, PR authors + reviewers, CODEOWNERS if present. Public repo → no privacy concern. |
| Identity mapping | `github_accounts` table | Maps a GitHub login → a Wayve `user_id`. Unmapped contributors appear as **reference names only**, not assignable. |
| Current load | `tasks` assigned to each user | Count of open (`to_do` / `in_progress`) tasks per candidate. Requires tasks to be first-class (see §7). |
| Time gaps | `meetings` / calendar | Busy blocks → free gaps in the near-term window. More gaps = more available. |

---

## 4. The scoring model

Two-stage: rank by expertise, then re-order by availability. Kept deterministic so every recommendation is explainable.

**Expertise score** (per candidate, for the task's candidate paths):
- weighted count of commits touching those paths,
- plus PR authorship + reviews on those paths,
- **decayed by recency** — recent work counts far more than old work (someone who left the code two years ago is a weak assignee),
- optional CODEOWNERS boost.

**Availability score** (per candidate):
- open assigned-task count (more open tasks → lower availability),
- calendar free-gap size in the near-term window (more free time → higher availability).

**Final ordering:** rank by expertise, then apply availability as a re-order/penalty so that a slightly-less-expert but free person can outrank an overloaded expert. Exact weighting is a tuning knob, but the shape is:

```
final ≈ expertise × recency − load_penalty + availability_bonus
```

Every candidate carries the raw sub-scores so the UI can explain: *"Recommended — authored 4 recent PRs in this area, 1 open task, ~6h free this week."*

---

## 5. Where AI is used (and where it is NOT)

- **AI IS used for:** mapping the free-text task to likely code areas/files; writing the natural-language "why recommended" sentence; (later) semantic "similar work" if keyword/path matching proves too coarse.
- **AI is NOT used for:** the actual ranking, the availability calculation, or the final pick. Those are deterministic and auditable — critical, because *who gets assigned work* is politically sensitive and must be explainable.

This mirrors the existing pattern in the AI agent: reads/analysis are fine to automate; the consequential action stays deterministic and (here) human-confirmed.

---

## 6. Reference names & visibility

- "Reference names" = contributors who worked on the same code, surfaced from **public** GitHub history. Because the repo is public and authorship is already visible on GitHub, this leaks nothing new.
- Still scope it to the linked repo's public history only — never infer from private/internal data.
- Mapped members show as assignable candidates; unmapped GitHub contributors show as reference names (handle only).

---

## 7. Schema / plumbing changes needed first

Today `tasks` are personal to-do items with **plain-text** `assigned_by` / `assignee` and no project link. Before any recommendation is meaningful, tasks must become first-class:

- a real `assignee_id` referencing `users` (not free text),
- a `project_id` linking the task to a project (and therefore a repo),
- optional skill/tag/area metadata to sharpen matching.

This is step zero — you cannot "recommend a user" for something that isn't assigned to real users.

---

## 8. Suggested API surface (sketch)

- `POST /api/tasks/suggest-assignee` — body: `{ project_id, summary, description }`; returns a ranked list of `{ user_id | github_login, expertise_score, availability, reason, is_reference_only }`.
- Recommendation is read-only and idempotent; saving the task with the chosen assignee stays a separate, explicit call.

---

## 9. Practical caveats

- **GitHub identity ≠ Wayve user** — only members who connected GitHub (`github_accounts`) are assignable; others are references.
- **Recency weighting is essential** — raw "touched this file" over-credits departed/inactive contributors.
- **Cache per repo/path** — don't hit the GitHub API on every keystroke; contributor maps change slowly and GitHub rate-limits.
- **Availability needs a defined window** — "free this week" vs "free today" must be an explicit choice.
- **Expertise ≠ availability** — always keep them as two signals; the whole point is to avoid overloading your best people.

---

## 10. Phasing

1. **Plumbing** — make tasks first-class (real `assignee_id`, `project_id`).
2. **Rule-based v1** — GitHub authorship on task-matched paths + open-task load + calendar gaps. No embeddings needed; works day one.
3. **Reference names** — surface public GitHub contributors, mapped vs unmapped.
4. **AI polish** — task→files mapping via the model + natural-language justifications.
5. **Later** — semantic "similar work" via embeddings/pgvector once path/keyword matching hits its ceiling.

---

## Summary

Grounding "similar past work" in **public GitHub history** makes the feature both privacy-safe and immediately buildable with no ML corpus. The two things to get right are **task→files mapping** (the AI's real job) and **GitHub↔Wayve identity mapping**. Everything else — expertise ranking, load, calendar gaps — is deterministic scoring you can explain to any member whose name shows up in a recommendation.
