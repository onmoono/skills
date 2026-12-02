---
name: moono-design
description: Research real crypto and web3 apps through the Moono MCP before designing, building or reviewing their UI. Use when designing a crypto flow (swap, bridge, stake, connect a wallet), reviewing a crypto screen or its code, or writing in-product copy for a crypto term.
---

# Moono design

Moono is a library of screens, flows and marketing sites from real crypto apps, tagged by the crypto user's journey, plus a glossary written from the side of the person holding the money. This skill turns it into evidence for crypto UI work: what real apps do, and what the person at the screen is worried about.

It is for crypto and web3 apps only. For any other UI, work without it: Moono holds nothing outside crypto.

## Before you start

The Moono MCP must be connected (server `https://onmoono.com/mcp`), on an account with Moono Pro. Images count toward a monthly allowance of 500 images and 3,000 calls. If the Moono tools aren't available, or a call says it needs sign-in, Pro or is over the month's allowance, stop and tell the person: in Claude Code they run `/mcp`, pick moono, then Authenticate; for every app, the steps are at https://onmoono.com/mcp/setup.

## Pick the workflow

Read the one reference that matches the job, and follow it step by step:

- **Design a crypto flow** (a new swap, deposit, claim or sign-in flow, in design or in code): [references/design-a-flow.md](references/design-a-flow.md).
- **Review a screen** (a screenshot, a Figma frame or a component's code) against the glossary's principles: [references/review-a-screen.md](references/review-a-screen.md).
- **Explain a term to users** (a label, helper line or warning for a word like APY, slippage or gas): [references/explain-a-term.md](references/explain-a-term.md).

A job that mixes them runs them in that order: research the flow, then review what you built, then write its words.

## Habits for every workflow

- **Research before building.** Pull the evidence first; write code or a design only once you can name the apps and screens it draws on.
- **Look at the images.** `search_screens` and `get_screen` send previews: describe what the image shows, and read tags as a hint. A screen you never looked at is a screen you can't describe.
- **Cite Moono links.** Every screen, flow, term and principle comes with a `url`. Each claim you make from Moono carries the link it came from, so the person can open it.
- **Tags are slugs.** `list_taxonomy` lists every screen type, UI element, flow type, app category and site section, each with its definition. Look a slug up there before guessing one.
- **Spend images on purpose.** Leave `with_images` on for the search you'll actually look at; turn it off for a search you only need for ids, and set `include_image` off when you already saw the screen.
