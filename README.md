# sl-an-ai — an AI copilot for Anaplan

![sl-an-ai overview](images/slanai-overview.png)


You know the drill. A ticket lands: *"Add a new commission tier for EMEA; make sure it doesn't break the rollup."* A few hours of clicking through modules. A formula that *looks* right but quietly nukes a downstream view. A model owner reviewing the change two days later. PLANUAL be damned.

Now imagine instead: you ping your AI from Slack(or what ver you have) during a meeting. *"Add a commission tier for EMEA, don't break the rollup."* It goes off, reads the model, drafts the change, dry-runs it on a local copy of the calc engine (yes, I rebuilt the calc engine — we'll get there), and twenty seconds later there's a green ghost row sitting in your grid with the predicted numbers. You hit Push or you hit Reject. That's it.

Oh and the AI bit is plug-replaceable. Claude, GPT, a local Llama if compliance is breathing down your neck. Your data never leaves the building.

> **"Isn't this CoModeler?"** No. Different thing, built independently, 100% home made by me (and an agent).
> But it's a whole new way to drive Anaplan and it can do... far more :D

Author: **Sviatoslav BESNARD** ([pro@slavi.dev](mailto:pro@slavi.dev))


## Table of contents

- [So what is it, actually?](#so-what-is-it-actually)
- [What it looks like](#what-it-looks-like)
- [The stack](#the-stack)
  - [1. APIs layer — the foundation](#1-apis-layer--the-foundation)
  - [2. slengine — a local Anaplan calculation engine](#2-slengine--a-local-anaplan-calculation-engine)
  - [3. MCP server — the Agent's hands](#3-mcp-server--the-agents-hands)
  - [4. sl-an-ai — the human-in-the-loop UI](#4-sl-an-ai--the-human-in-the-loop-ui)
- [What it can do today](#what-it-can-do-today)
- [Talk to me](#talk-to-me)

## So what is it, actually?

Anaplan is the planning/finance/whatever system for a lot of huge companies — comp plans, supply chain, FP&A, headcount, S&OP.
It's a big surface, the stakes are high, and somehow in 2026 it's still entirely hand-built: every module, every line item, every formula, every list is a manual click.
No real preview.
No "undo this structural change".
No Git (incomming but not yet there).
A copilot-like AI yes, but not enough in my pov.

Meanwhile your ticket queue does not care. *Add a region. Re-shape the comp curve. Migrate a calendar. Refactor those three modules that nobody touches because they're too scary.*

The actual hard problem is **safely evolving an existing model** without nuking it. That's what this tries to do:

1. The Agent reads your model end-to-end (modules, line items, formulas, dependency graph) before it proposes anything. For big models — tens of thousands of line items where dumping the whole metadata blob would burn any LLM's context — there is a bundle of targeted exploration tools (search, inspect by scope, dependency closure, trace-a-cell) so the Agent zooms in instead of drowning.
2. It plans the change. Multi-step. Including the boring stuff — DISCO-compliant SYS modules, properly-formatted line items, naming conventions, the things PLANUAL says you should do and no human has time to enforce. HUM I mean I do, of course. Don't look like I don't >.>!
3. It dry-runs every operation (op) against a local calculation engine that mirrors your tenant. Blast radius is visible *before* anything ships.
4. The proposal lands in your browser, rendered natively inside the Anaplan grid — ghost rows, ghost columns, predicted numbers, a toggle to flip between today and the proposed state. You review it like a Pull Request.
5. You hit Push. Or Reject. The Agent was never trusted to commit on its own.

And because the AI is plug-replaceable (any MCP-speaking LLM works — Claude, GPT, a local model on a workstation), your model's data never has to leave your network.

## What it looks like

The Agent proposes a new line item. The extension paints it as a green ghost row right inside the live Anaplan grid, with per-member predicted values computed locally — and a Push button.

![Ghost row inside the live Anaplan grid](images/ghost-row.png)

The ghost row is a real selectable, scrollable, formatted row in Anaplan's grid (not a tooltip, not a popup — it looks and behaves exactly like a normal row). Every cell already shows the predicted value for the proposed formula.

Now the fun part. There's a small pill near the top of the grid:

> **Normal | ✦ Proposed**

Click it. The grid you were looking at — your real model, today — tints with green ghost rows, blue edits, red deletions, the proposed module rename in the header. You're looking at the model as it would be if you accepted every pending change. Click again — back to today. One toggle, full diff, no rebuild, no refresh.

![Normal ↔ Proposed toggle](images/live-proposed-toggle.png)

The side panel (right edge of the screen) shows every pending change the Agent has staged, with the diff, the predicted impact, the rationale, and Push / Reject buttons:

![sl-an-ai pending changes panel](images/slanai-panel.png)

You hit Push → the change goes to the tenant. You hit Reject → the ghost evaporates. Nothing else moves.

## The stack

```
┌─────────────────────────────────────────────────────────────────────────┐
│  sl-an-ai     Browser extension. Ghost rows + cells + Push UI.          │
├─────────────────────────────────────────────────────────────────────────┤
│  MCP server   The Agent's hands. Exposes every capability as a tool.    │
├─────────────────────────────────────────────────────────────────────────┤
│  slengine     Local Anaplan calculation engine. Dry-runs.               │
├─────────────────────────────────────────────────────────────────────────┤
│  APIs layer   Talks to Anaplan. The foundation everything sits on.      │
└─────────────────────────────────────────────────────────────────────────┘
```

The flow when the Agent works: it calls a tool on the MCP server, which either talks to Anaplan through the APIs layer or runs a dry-run through slengine; the result lands in sl-an-ai for human review.

Each of these is a thing on its own, by the way. The API layer alone has been useful for years.

### 1. APIs layer — the foundation

This is where the story actually starts. A couple of years ago, on free evenings and weekends, I started building a JavaScript library that talks to Anaplan. Reads, writes, model structure, list items, actions, the whole surface. No agents, no AI — just *"why is there no decent way to drive Anaplan from outside Anaplan?"*

Here's the catch: Anaplan's public REST API does not let you make structural modifications. You can read, you can run actions, you can write cells — but you cannot create a module, add a line item, edit a formula, or restructure a list. From outside the UI, structurally, you're locked out. So a big chunk of this layer is a custom-built client, born from a lot of reverse engineering — watching what the Anaplan UI itself sends on the wire, figuring out the shape of the calls it makes, and rebuilding that surface as a clean library other code can call.

There are actually two reverse-engineered transports living side by side: a JSONRPC client for the structural ops (`createModules`, `createLineItems`, `editLineItem`, …) and a STOMP-over-WebSocket client (Anaplan's own variant of STOMP) for live grid streaming — single-cell reads and writes, dimension subscriptions, grid subscriptions, to avoid overloading the normal API.
In addition, there's a whole set of functions to connect to the normal public API (Integration V2, Auth).
And there is an abstraction layer on top of that, to make it easier to use and not have to deal with the raw transports :D

A couple of years in, it is the foundation everything else sits on. Boring on paper, indispensable in practice — and the *only* reason an Agent can actually create that new SYS module on its own.

### 2. slengine — a local Anaplan calculation engine

> Yes. I built enough of Anaplan's calculation engine to evaluate your formulas locally.

**What it is.** Slengine is a local engine that does what Anaplan does — load a model's structure, evaluate formulas, propagate values through the dependency graph — but on your laptop, on a copy of the model. It knows about `IF`, comparison, AND/OR/NOT, arithmetic, `LOOKUP`, `SUM` / `MIN` / time navigation `CUMULATE`, `TIMESUM`, composite and self-referential hierarchies, subset-bounded aggregation, multi-dimensional modules, etc etc etc. It has its own dependency graph and decides on its own what upstream modules need to be loaded to evaluate the expression you asked about.

The point is not just to evaluate formulas *that already exist* in your model. It evaluates formulas that don't exist yet — proposed line items, edited formulas, structural changes the Agent is still drafting. That's the whole game. slengine is what lets the Agent answer the question "*what would happen if I did this?*" without doing it.

(Yes, slengine mirrors what Anaplan does and tries hard to be smart about it. Your laptop is not a server farm — so we cache, we lazy-load, we materialize only what the formula actually needs. We do what we can, even if it means a bit of work for mere mortals.)

**Why this exists — the pain story.** You're on call. A user reports a bug in prod — wrong commission rollup on some EMEA reps. You cannot reproduce it in dev. You debug in prod (yes, yes) and form a hypothesis: *"if I change this formula on `LI_NetCommission` from `X` to `Y`, it should fix it."* But you don't know. To find out, you'd have to clone the model, sync it with prod, edit the line item, run the calc, compare — burning an afternoon and risking a half-fixed model getting synced back. And if the model is 200 GB, you are *very much* screwed: you don't even have 200 GB free on your workspace, and workspace size is money and more money to Anaplan is less money to ~~me~~ my company.

Slengine collapses that loop.
The Agent gives it the formula `Y`, slengine pulls the upstream it needs, computes the new value, hands it back.
No edit on prod.
No edit on dev.
No revision tag.
No sync.
Just a prediction.
In seconds.
Without hallucinations.

**What slengine does, concretely:**

- **Parses and evaluates Anaplan formulas** locally.
- **Auto-loads the model structure transparently.** The Agent says *"evaluate this expression in module X"* and slengine pulls the modules, line items, dimensions, lists, time it needs — *including the propositions that don't exist yet in Anaplan*. That's the whole power of slengine.
- **Has its own dependency graph.** Ask for a predicted value and it auto-materialises every upstream module that feeds into it — chained five modules deep if it has to. The Agent doesn't have to wire up a thing. Its not yet overpowered since its doesn't handle time PREVIOUS / NEXT cells by cells but it's on the pipe.
- **Stages many changes, dry-runs them, commits them transactionally, rebases if the live tenant drifts.** Like Git, for Anaplan changes. And if op 7 of 10 fails on commit, the previous 6 are auto-reverted through an inverse-op table. All-or-nothing.
- **Throws on unimplemented.** When slengine hits a formula it doesn't yet support, it raises a typed error — it never silently returns a wrong number. There's also a public Divergence Ledger that lists every place slengine knowingly differs from Anaplan, with status and evidence. The honesty layer.

And — important — slengine is used by the Agent, not by you directly. You never type into a slengine CLI. The Agent calls it under the hood, on every proposed change, before the change ever lands as a ghost in your browser. The safety is automatic; it helps the Agent, and through the Agent, it helps you.

What it doesn't yet do: a bunch of stuff. Most text manipulation (everything beyond `FIND`), financial functions, ranking and statistics, the calendar, scalar variadic `MIN`/`MAX`, a handful of long-tail items and some weirde corners. Haven't gotten to it. It does the formulas that actually show up in real models — the long tail is a "later" problem.

And even if its not yet full implemented, it's transparent to the Agent. The agent know that this formula is not yet supported but it will not block the work. The agent can still commit the formula to the staging queue, the human can still review it, and validate it.

### 3. MCP server — the Agent's hands

[MCP](https://modelcontextprotocol.io/) (Model Context Protocol) is the spec for letting an LLM call tools. Claude speaks it. ChatGPT speaks it. Anything that speaks MCP can drive Anaplan through this server.

The Agent gets a clean tool surface, grouped by intent:

- **Read** — list models; inspect modules / line items / lists (with PLANUAL lint and anomaly flags as a side dish); read grid data; search line items, modules, and formulas; trace how a cell is calculated (yes yes — basically a custom-built drilldown F8, but built for the Agent to use); auto-generate model documentation; read users; read import definitions and data-source columns.
- **Write structure** — create / edit / delete modules, line items, lists; edit line item formula / format / summary; scaffold a DISCO-compliant SYS module; rename entities; create / delete saved views; manage list & hierarchy properties. Plus single-cell writes via the WebSocket transport.
- **Actions & imports** — discover actions and imports; run them; poll async task status; inspect datasource columns; copy or delete a model.
- **Safety layer** — every slengine capability (evaluate, assert, materialise, dependency closure, push, push-one, reset, reject-one, log, revert, rebase, structural hash, diagnostics) is exposed as an MCP tool. And every write tool above takes a mode: `preview` returns a dry-run envelope (predicted post-state + structural diff + lint findings), `commit` records the op into a local staging queue without touching Anaplan. The Agent uses these before every write.

The Agent's actual workflow looks like this. Picture the scene: *aaaaah, the world is on fire, marketing can't input their expenses, the close is on Friday, everyone is about to diiiiiie* — you ping the Agent:

```
inspect the relevant module
→ search for line items related to the request
→ trace the cell that's misbehaving
→ propose a formula change
→ dry-run via slengine, see the predicted result
→ if it looks right, commit it to the local staging queue
→ ghost row appears in the browser
→ human clicks Push → server calls anaplan_slengine_push_one → change lands in the tenant
```

Plug in any LLM that speaks MCP and that workflow runs. Claude, GPT, whatever. Local model if compliance is being compliance.

### 4. sl-an-ai — the human-in-the-loop UI

The browser extension. The part you actually see.

Here's how a session actually starts. You open Anaplan. You hit the toolbar icon. The side panel slides in from the right edge. The panel itself doesn't have a chat box — today the Agent runs in whatever MCP-speaking client you prefer (Claude Desktop, Cursor, a CLI). You type your ask there:

> *"Marketing's saying their forecast doesn't roll up to the EMEA total. Look at the comp module and figure out what's wrong."*

The Agent goes off. A few seconds (or a few minutes, on a big model) of inspect / search / trace / dry-run. Then proposals start appearing in the panel: a formula edit on one line item, a new SYS module for the missing mapping, a list-property tweak. Each card carries a diff, the predicted impact (computed via slengine), a rationale, Push / Reject buttons.

And in the grid behind the panel, the proposals show up — as ghost rows, ghost columns, ghost cells, with real numbers, annotated, reviewable.

The two pieces that make it feel real:

- **The Normal ↔ Proposed toggle** (above) — one click, the whole grid flips between "today" and "the world if I accept everything". It's the dumb little thing that turns out to be the most fun.
- **Outbound safety scrub.** Ghosts live in a reserved id namespace (the band sits well below `-1e12`, way under any real Anaplan longId and well clear of Anaplan's small-negative sentinels). Every outbound request from the browser to Anaplan is scanned, and any reference to a ghost is blocked before it reaches the network — fail-closed on XHR, fetch, sendBeacon, WebSocket. If the scrubber itself throws on a write, the write is blocked anyway (paranoid by default, because I really don't want to be the guy who pushed a ghost row to prod).

## Talk to me

This is a thing I built for fun, on evenings and weekends, because I think Anaplan should be more than Anaplan is. An agent that ships a ticket while you're in standup. A dry-run that catches the broken rollup before it goes live. A Pull-Request-style review for structural changes. None of that exists in the official product — and it probably should. So... here we are :)

- **Email:** [pro@slavi.dev](mailto:pro@slavi.dev)
- **GitHub:** [github.com/slavi010](https://github.com/slavi010)
