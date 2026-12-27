# Argos plan

The one place for every idea and plan for argos (the Royal Sarbut loyalty card platform), so nothing gets lost.

**Rules (owner, 2026-12-27)**
- Every new idea or plan goes in here, in the same session it comes up. Nothing is deleted: a dropped idea moves to §6 with the reason.
- An item's status changes in the same commit as the work.
- Plans for integrations also live here. `integrationargos.md` and `documentationargos.md` are written **only after the
  thing is built and the owner says to write it**. Never on Claude's own initiative.
- Only this repo is changed. `rhea`, `sarang`, `runepos` and `runegate` are read only from here.
- Long designs may get their own file in `docs/plans/`, linked from the board.

**Status:** Idea (not decided) → Planned (owner agreed) → Next → Building → Built → Checked (owner tried it). Also: Postponed, Dropped.

**Who raised it:** O = owner, C = Claude's suggestion, R = already promised in the README.

## 1. Board

Only items marked O or R come from the owner's side. Everything marked C waits for a yes or no.

| # | Work | From | Prefix | Status |
|---|------|------|--------|--------|
| D1 | Demo v1: stores sign up, make cards, platform owner approves, customers see their cards | R | - | Built 2026-12-01 (`62e7c8a`) |
| D2 | Demo v2: owner features per card, own branch types, WhatsApp sender options, customer look, alerts, history, slip codes | R | - | Built 2026-12-01 (`c451f93`) |
| D3 | Demo v3: Sarang's earning rules, points cards, claim window, connections, pretend KDS sync | R | - | Built 2026-12-02 (`02dbf4d`) |
| T1 | This tracker, plus empty integration and documentation files | O | `po:` | Built 2026-12-27 |
| A1 | Design review of every demo screen (phone, desktop, dark, large text), ending in a ranked fix list | C | `po:` | Idea |
| A2 | Fix what the owner picks from A1 | C | `g:` | Idea, after A1 |
| A3 | Close the gaps in the demo (§3) | C | `g:` | Idea |
| B1 | Real platform: decide server, database and logins (§4) | R | `po:` | Idea, needs the answers in §5 |
| B2 | Real platform: server with stores, branches, cards and members kept apart per store | R | `go:` | Idea, after B1 |
| B3 | Real logins: customer WhatsApp code, store owner, platform owner | R | `go:` | Idea, after B2 |
| B4 | Real loyalty engine, taken from Sarang's (§4.1) | R | `go:` | Idea, after B2 |
| B5 | Connect the demo's screens to the server | R | `g:` | Idea, after B3 and B4 |
| C1 | Kitchen display (Rhea) sends delivery-app orders to argos | R | `po:` then `go:` | Idea, after B4 |
| C2 | Till (RunePOS) sends sales to argos | C | `po:` then `go:` | Idea, after B4 |
| C3 | Sarang shop as a store on argos | C | `po:` then `go:` | Idea, needs an answer in §5 |
| C4 | Paid plans for stores, with payment through Runegate | C | `po:` | Idea |

C1 to C3 also need changes in the other repos. Those are built in those repos' own sessions, not from here.

## 2. Where argos stands today

- One file, `index.html`. All data is pretend and stays in that browser. No server.
- Three sides: store owner, platform owner, customer.
- Stamp cards and points cards; stamps per order, per amount or per item, with an own rule per branch type.

## 3. Gaps found in the demo (read in the code, 2026-12-27)

- [ ] **A reward is never marked used.** Codes are made and shown, but no screen lets a store accept one, so a reward only ends by its date.
- [ ] **An order has no order number.** Giving the same order twice stamps twice. Sarang's rule is one stamp per order, ever.
- [ ] Sarang features the demo does not have, each to be marked wanted or not wanted:
  - [ ] minimum items and written rules on a reward
  - [ ] Next Reward (a short-lived reward for the next order)
  - [ ] Blind Box that opens only after the order is done (the demo has "blind box" only as a reward type)
  - [ ] welcome reward for a new member
  - [ ] cancelled orders give rewards back
  - [ ] QR slip for new members only
  - [ ] reward cost and a numbers dashboard for the store
  - [ ] ban, flag and void for misuse
  - [ ] rewards or member code shared between a store's own cards
  - [ ] Indonesian as well as English

## 4. Real platform: what is known so far

The README says: Netlify server, these same screens, Sarang's loyalty engine.

### 4.1 Reusing Sarang's engine
- It is on Sarang's **`dev`** branch, not `main` (`netlify/functions/loyalty.mjs`, notes in `docs/loyalty.md`; read at `6ec3694`).
- It already has one card per store, member and reward codes, QR slips, claims, WhatsApp login codes and the kitchen display's calls.
- **It is made for one owner with several stores.** Argos has many owners who must never see each other's members, orders or keys.
  That separation is the main new work and has to be designed first (B1), not added later.

### 4.2 Must be right before real stores use it
- Each store's data is separate, and checked on the server on every request.
- Each branch key works for that branch only, can be replaced, and is stored scrambled.
- One order stamps once, also when it is sent again.
- A reward code works once, also when two tills try it at the same moment.
- WhatsApp codes have limits (per number, per hour, per day), so nobody can run up messages.
- Customers' phone numbers: who may see them, how long they are kept, how a customer asks for removal.

## 5. Questions for the owner

| # | Question | Answer |
|---|----------|--------|
| Q1 | Does Sarang move onto argos as its first store, or stay on its own system? | |
| Q2 | Where does the database live: Supabase (Sarang's code already supports it) or something else? | |
| Q3 | Who sends the WhatsApp login codes at the start: one platform number for all stores, or each store's own? | |
| Q4 | Is it free for stores, or paid? If paid: per branch, per month or per member? | |
| Q5 | Is the public name "Royal Sarbut" or "Argos"? Sarang's own card is also called Royal Sarbut. | |
| Q6 | Which features in §3 are wanted? | |

## 6. Postponed and dropped

Nothing yet.

## 7. Idea inbox

New ideas land here first, with date and who raised it, then move to the board.

| Date | Idea | From |
|------|------|------|
| | | |

## 8. Change log

- 2026-12-27: file made. Sources: README, `index.html`, git history, and a read-only look at Sarang and Rhea.
