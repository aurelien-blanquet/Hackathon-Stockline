# Aravis Voice Sales Copilot — Stockline Voice Hackathon (Team 09)

> 24-hour hackathon (23–24 Nov 2026) organised by **Stockline**, which builds ERP software for food wholesalers.
> Brief: build the most useful **voice agent** on top of a wholesaler's ERP, judged live by a jury on three axes:
> **smart, fast, natural**.
> Repo: [aurelien-blanquet/Hackathon-Stockline](https://github.com/aurelien-blanquet/Hackathon-Stockline)

---

## The company and the problem

Each team got a fictional wholesaler with 3 years of ERP history. Ours was **Crèmerie des Aravis**: cheese, raclette
and charcuterie delivered to ski-resort restaurants, hotels and grocers in Haute-Savoie.

**The problem we picked: phone orders and the margin behind them.** In the data:

- **48 % of orders come in by phone** (10,828 of 22,612). That's about 9 calls a day, with ~7 lines per order.
- Every call is **typed back into the ERP by hand** by one of 3 sales reps. Chefs call after service (2 pm) or late at
  night, but there's no night switchboard, so evening messages sit until 7 am.
- The trade is full of traps. « une raclette » means a 6 kg wheel, « reblo » can be farmhouse or dairy, and then
  there's « comme d'habitude ».
- Margins are thin and products perish. When a customer asks for something we're short on, today someone has to
  call producers one by one after hanging up, and each customer's need is bought separately at the small-lot price.

**Why voice:** the customer is in the kitchen with their hands full, and the phone is already their main channel. On
the buying side, producers negotiate by phone too.

## What we built

### 1. A voice agent that turns a call into a correct ERP order

> caller identified → house product names resolved → usual basket loaded → stock and negotiated price checked → draft
> order written → spoken read-back → confirmed only after an explicit « oui » → written recap sent (SMS / WhatsApp /
> e-mail)

It handles the cases the jury throws at it: « comme d'habitude », stock-outs, blocked accounts, credit close to the
limit, days with no delivery, changes of mind, complaints, prospects and internal stock questions.

### 2. A network of AI agents that negotiates with producers ⭐

This is the part I spent most of the hackathon on: **a buying side where AI agents negotiate against each other in
real time**, so the wholesaler buys better without a human on the phone.

- **One central buyer agent + one agent per producer, all running at the same time.** Each producer agent has its own
  personality, taken from its supplier sheet: way of talking, reliability ★, flexibility ★, and « prix fixe, aucune
  remise » for some. All calls run concurrently and share a live offer board. The buyer plays them against each other
  (« J'ai une offre à 12,37 € ailleurs, vous vous alignez ? ») without ever naming the rival.
- **Negotiation levers learned per producer.** The buyer has 5 arguments: competitor price, volume, season-long
  loyalty, payment on delivery, and flexibility on the delivery day. Each producer reacts to them differently (a hidden
  trait). The buyer only sees what each argument actually got it, remembers that per producer, and picks the next
  argument with a **UCB bandit**. Round after round it opens with the argument that works on *that* producer. The
  memory survives restarts.
- **The numbers are code, the voices are models.** Opening price, floor (never below), capacity, counter-offers and
  the final allocation (cheapest reliable cover, within capacities and minimum orders) are deterministic and tested.
  The LLM only *says* the numbers in each producer's style. If it gets a figure wrong, a template replaces its sentence.
  That way an agent can never sell at a loss or invent a price, every decision can be explained, and it runs without
  API keys.
- **« Le marché du matin »**: every morning the buyer runs a full round across the supply chain (9 producers called in
  parallel). It restocks each product to its **economic lot**, the cheapest per unit sold over 1 to 6 weeks, instead of
  exactly one week. Purchase orders are prepared as **drafts the owner approves** before anything is sent. A dedicated
  page shows the round live: one tile per producer (ringing → negotiating → final offer → kept), and you can click a
  tile to listen.
- **Fast enough for a phone call**: the whole negotiation is computed first, in synchronized rounds on the same
  snapshot, with early stops at the floor. Decision in **61–185 ms**, purchase orders written in **104–348 ms**. Only
  the human-readable replay takes longer, and it runs in the background.

### 3. Live markets inside customer calls ⭐

When a caller asks for more than we have, the agent **launches a mini-market during the call**. It does the same
negotiation with every producer who can deliver in time, in a few ERP reads (~0.1 s) and with no model call.

- The caller hears **every option with its price**: our stock, then each producer's negotiated offer (quantity,
  delivery day, price), then similar products in stock. The best combination is marked as recommended.
- The negotiation stays behind the scenes: the caller hears the best offer, never who came down or by how much.
- On screen, a « Négociation en direct avec N producteurs » panel shows the producers competing while the customer is
  still on the line.
- On the caller's « oui », the agent places one draft purchase order per producer kept (idempotent: no duplicates).

### 4. Group buying by provisional purchase order ⭐

My idea for turning several small customer orders into one big supplier order, without making anyone wait:

- The **first customer's « oui »** creates the producer purchase order immediately, as a draft.
- When **another customer** needs the same product, that draft is **improved instead of duplicated**: one new
  negotiation for the combined quantity, with a lower price per kg thanks to the bigger lot (1.5 % per doubling, up to
  5 %) and one delivery. If another producer now beats the price, the old draft is cancelled and replaced.
- Only producers who can deliver **in time for every customer in the group** are asked.
- Customers keep the price and day they were promised during their call. The saving is margin for the wholesaler and
  is shown on screen (e.g. « Achat groupé : 3 clients, acheté seul 409,61 € → ensemble 395,33 € »).
- There's no peak-hour window and nothing is held in memory: every order exists in the ERP from the first yes, so a
  restart loses nothing.

### 5. Selling side: price committee and sales posture

- **« Le comité de prix »**: on a big order or « c'est trop cher », four agents work in parallel (buying, stock,
  credit, sales). An ERP arbiter ranks their offers by expected margin, within hard limits (max 5 % discount, never
  below cost + margin, nothing for blocked or late payers).
- **Sales posture**: the agent reads the caller's signals and makes one concession per objection. It never pushes
  after a no.

## Results

All measured with the same scripted scenarios (`scenarios/run.py`, typed turns, ERP reset each time). t0 = end of the
caller's turn.

| | Stockline base kit | Our final version |
|---|---|---|
| Scenarios passed | 7/13 | **15/15** (Haiku, 3 stable runs) |
| First real answer (median) | ~4.5 s | **~0.6 s** |
| « oui c'est bon » → confirmed | full model round-trip | **< 0.2 s, no LLM call** |
| Morning market (9 producers) | — | decision 61–185 ms, POs 104–348 ms |
| In-call market | — | ~0.1 s, no model call |
| Automated tests | 86 | **275** |

The negotiation engine alone is about 2,350 lines (`apps/ai/app/market/`, price committee, market tools) with
dedicated test suites for the strategy, the rounds, the in-call market, the learned levers and the price committee.

## My role

Team of 6, split into three pods (Fast / Smart / Natural & proof), each with its own Claude Code session.

- **Built the multi-agent negotiation network**: the core `negotiate()` engine, the concurrent buyer/producer agents,
  the learned levers, the morning market, and its daily restock with economic lots and owner approval. I iterated on it
  for most of Tuesday, from the first concurrent round to the final polish (« un produit, un producteur »: every
  producer quotes to put pressure on the price, but the usual one delivers its product in full).
- **Brought the market into customer calls** (`express-market`): live sourcing during the call, every option with its
  price, supplier POs on the caller's « oui ».
- **Designed and built group buying** by provisional purchase order.
- **Smart pod lead** (with Iyad): agent tools, agent loop, backend business services. **Single owner of
  `prompts.py`**: every prompt change from the other pods went through me.
- **Coordination**: pushed the kit to `main`, kept the team snapshot (`docs/CURRENT_STATE.md`) up to date at every
  sync, ran the branch and merge rules.
- **Pre-kickoff starter**: a first version of the copilot (confirmation guard, sequential writes, domain prompt, 86
  tests), archived on branch `archive/starter-v0`.
- **Demo**: drove the live demo during the pitch.

## Stack

Python 3.12 · FastAPI · SQLite (ERP) · asyncio (concurrent agents) · React / Vite / Tailwind · Anthropic Claude
(Sonnet + Haiku) · Soniox (STT) · ElevenLabs (TTS) · Docker. About 95 commits in ~27 hours.

## Known limits

- Producer agents are simulated (personalities from the supplier sheets). The next step would be a real producer, or a
  juror, negotiating by voice with the buyer.
- Push-to-talk only, and no real phone line: calls are simulated on the Voix page.
- Most latency figures come from typed scenarios. End-to-end microphone figures were only measured partially.
