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

**Owner's goal (2026-12-27):** argos is for many separate owners (tenants), each with their own brands and stores. Sarang's own
Royal Sarbut stays as it is and is not touched now.

Only items marked O or R come from the owner's side. Everything marked C waits for a yes or no.

| # | Work | From | Prefix | Status |
|---|------|------|--------|--------|
| D1 | Demo v1: stores sign up, make cards, platform owner approves, customers see their cards | R | - | Built 2026-12-01 (`62e7c8a`) |
| D2 | Demo v2: owner features per card, own branch types, WhatsApp sender options, customer look, alerts, history, slip codes | R | - | Built 2026-12-01 (`c451f93`) |
| D3 | Demo v3: Sarang's earning rules, points cards, claim window, connections, pretend KDS sync | R | - | Built 2026-12-02 (`02dbf4d`) |
| T1 | This tracker, plus empty integration and documentation files | O | `po:` | Built 2026-12-27 |
| A1 | Design review of every demo screen (phone, desktop, dark, large text), ending in a ranked fix list | C | `po:` | Idea |
| A2 | Fix what the owner picks from A1 | C | `g:` | Idea, after A1 |
| A3 | Demo: use up a reward, order numbers, brands above branches (§3) | C | `g:` | Idea |
| M1 | Free and paid model: agree it (§9) | O | `po:` | Idea, first proposal written |
| B1 | Real platform: decide server, database and logins (§4) | R | `po:` | Idea, can start; Q7 to Q10 in §5 are still open |
| B2 | Real platform: server with stores, branches, cards and members kept apart per store | R | `go:` | Idea, after B1 |
| B3 | Real logins: customer WhatsApp code, store owner, platform owner | R | `go:` | Idea, after B2 |
| B4 | Real loyalty engine with **all** of Sarang's loyalty features (§4.1, §10), in several builds | O | `go:` | Planned, after B2 |
| B5 | Connect the demo's screens to the server | R | `g:` | Idea, after B3 and B4 |
| C1 | Kitchen display (Rhea) sends delivery-app orders to argos | R | `po:` then `go:` | Idea, after B4 |
| C2 | Till (RunePOS) sends sales to argos | C | `po:` then `go:` | Idea, after B4 |
| C3 | Sarang moves onto argos as a store | O | `po:` then `go:` | Postponed: owner says yes, but not now |
| W1 | WhatsApp login codes: store's own WhatsApp server, or argos's shared numbers (§8) | O | `go:` | Planned, with B3 |
| W2 | WhatsApp chat on KDS Rhea for argos stores (§8, §10) | O | `po:` then `go:` | Planned, after C1 and W1 |
| M2 | Build plans, limits and credits | O | `go:` | Planned, after M1 and B4 |
| C4 | Stores pay argos by QRIS, confirmed by Runegate | C | `po:` | Idea, after M2 |

C1 to C3 also need changes in the other repos. Those are built in those repos' own sessions, not from here.

## 2. Where argos stands today

- One file, `index.html`. All data is pretend and stays in that browser. No server.
- Three sides: store owner, platform owner, customer.
- Stamp cards and points cards; stamps per order, per amount or per item, with an own rule per branch type.

## 3. Gaps found in the demo (read in the code, 2026-12-27)

These are gaps in the **argos demo only**. Sarang's own notes (`dev` branch) say its Royal Sarbut handles the first two.

- [ ] **A reward is never marked used.** The customer gets a code, but no store screen accepts one, so a reward only ends by its date.
- [ ] **The store's "Give a stamp" form has no order number.** Sending the same order twice stamps twice. (A QR slip is safe: it works once.)
- [ ] **No brand level.** The demo has store → branches. The owner's plans count per brand, so argos needs owner → brand → branch / store.
- [ ] Sarang's other loyalty features: all wanted (owner, 2026-12-27), listed in §10.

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
| Q1 | Does Sarang move onto argos? | Yes, but not now (2026-12-27) |
| Q2 | Is the database Supabase? | Yes, but not yet, because argos is still being built (2026-12-27) |
| Q3 | Who sends the WhatsApp login codes? | Both: a store's own WhatsApp server, or argos's shared numbers taking turns (2026-12-27) |
| Q4 | Free or paid? | Both. Details still open, see §9 (2026-12-27) |
| Q5 | Public name? | Argos for now (2026-12-27) |
| Q6 | Which Sarang features? | All of them, including WhatsApp chat on KDS Rhea (2026-12-27) |
| Q7 | Can one owner login hold several brands? Suggested: yes | |
| Q8 | Is a customer one Argos account with a card per brand, and no brand can see the customer's other brands? Suggested: yes | |
| Q9 | Is the money model in §9 right: a monthly plan per brand, plus credits? | |
| Q10 | When a store reaches its limit or runs out of credit, do existing customers keep earning? Suggested: yes | |

## 6. Postponed and dropped

Nothing yet.

## 7. Idea inbox

New ideas land here first, with date and who raised it, then move to the board.

| Date | Idea | From |
|------|------|------|
| | | |

## 8. WhatsApp

**Owner's decision (2026-12-27):** a store can use its own WhatsApp server, or argos's shared one. The shared one has several
numbers that take turns (round robin).

Suggestions, not decided:
- **Let the customer send the code to us** as the normal way ("Log in with WhatsApp" opens a ready message). Argos then sends
  nothing, or only a short reply. Sarang's engine already has this way as well as sending a code.
- **Take turns between customers, not for one customer.** The same person always gets codes from the same number while it works;
  codes from changing numbers look like a scam. If a number fails, the next one takes over and argos warns the platform owner.
- **Limits** per customer, per store and per number each day, so one store cannot use up or endanger the shared numbers.
- **Risk:** Sarang's server types (GOWA, Baileys) are not WhatsApp's official API, so WhatsApp can block a number. With shared
  numbers, one block touches many stores. The official API should be a possible sender too.
- **Shared numbers are for login only.** Chat, order updates and auto-replies need the store's own number, because a customer's
  answer to a shared number cannot say which store it is for.

**KDS Rhea:** it keeps one shop address and one key today (`shopUrl`, `shopKey`). One kitchen with some stores on Sarang and
some on argos would need a Rhea change. Not needed while Sarang stays separate.

## 9. Free and paid (first proposal, not decided)

**Owner's ideas (2026-12-27), kept as said:** free and paid; a limit on members per brand and on branches / stores; a fixed price per
month for members per brand plus n branches / stores; or top up credit, used for stamp claims, login codes from our WhatsApp, or
transactions per brand from our till or theirs. More ideas may follow.

**Suggestion: a store picks one of three ways to pay, per brand.**

| Way | For | What it gives |
|-----|-----|---------------|
| **Free** | trying it, very small shops | 1 brand, 1 branch, a small number of active members, the basic card, "Powered by Argos" on the card |
| **Monthly** | normal shops | a member limit and a number of branches included; more branches and members cost extra; all features |
| **Credit** | busy only sometimes, no monthly bill | 1 credit for each **order that gives a stamp** |

- **Login codes from argos's shared numbers** use credit in every way to pay, with some free each month. A store with its own
  WhatsApp server pays nothing for them.
- **Charge per order, not per claim.** One order is one credit. The store can check it against its own orders, and it is the same
  price from our till, their till or a delivery app. An order sent twice costs once.
- **Count active members** (at least one order in the last 30 days), not everyone who ever joined. Otherwise a store pays more
  each month for people who left.
- **Never punish the customer.** At the limit, or with no credit: existing members keep earning and using rewards, **new** members
  cannot join, and the owner gets warnings at 80% and 100%. Credit may go a little below zero; the next top-up pays it.
- **Later:** WhatsApp chat on KDS Rhea and Blind Box / Next Reward could be a higher plan; a cheaper yearly price; a free first month.
- **Prices:** none chosen. They need the real cost of WhatsApp and the server per store, and what shops here will pay.
- **Build order:** count members, branches, orders and login codes from the first real build, even while everything is free. The
  prices can then be based on real numbers.

## 10. Sarang features to bring over (all wanted, owner 2026-12-27)

Source: `docs/loyalty.md` on Sarang's `dev` (`6ec3694`). Each one has to be made separate per tenant. Before building, check that
file again: Sarang keeps changing.

**Cards and stamps**
- [ ] A card per store, card switcher, stamp and card animations
- [ ] Sharing between one brand's own cards: "rewards work at all stores", "one member code for all stores"
- [ ] One stamp per order, claim window, daily and per-order limits
- [ ] QR slips: 24 hours, reprint cancels the old one, new members only, short links, join QR when stamps are off

**Rewards**
- [ ] Reward codes that work once; also in delivery-app order notes
- [ ] Minimum items and written rules on a reward
- [ ] Next Reward, Blind Box, and both together
- [ ] Welcome reward for new members
- [ ] Cancelled orders give rewards back or cancel them

**Members and owner**
- [ ] Order history, rewards history, alerts, member help
- [ ] Member address book, member picture, invite after an order
- [ ] Ticket messages, greeting pools, printed promo for orders without a code
- [ ] Reward cost and the numbers dashboard, also on KDS Rhea
- [ ] Ban, flag and void; a safety question before dangerous actions

**WhatsApp**
- [ ] Login: the customer sends us a code, or we send a code
- [ ] Several numbers, each with its own jobs, name and tag
- [ ] Order updates with STOP, daily limits and delivery ticks
- [ ] Keyword auto-reply with limits
- [ ] Chat on KDS Rhea: read, reply, last orders of the customer, block, messages typed on the shop's phone

Order updates and address book belong to a shop's own web orders at Sarang. Argos has no web shop, so how they work here is
decided in B1.

## 11. Change log

- 2026-12-27: file made. Sources: README, `index.html`, git history, and a read-only look at Sarang and Rhea.
- 2026-12-27: owner answered Q1 to Q6. Added WhatsApp (§8), money proposal (§9), Sarang feature list (§10), Q7 to Q10.
