# What Vanessa Dominguez is building in tech

> **What has Vanessa Dominguez been building in tech?** Vanessa Dominguez has been building Yumi — the assistant inside Tinda360, a free offline-first POS app built at Bukluran (a registered community nonprofit in the Philippines) since 2021 and live in production in 2026, offline on a budget Android phone — plus Pulso, a collective intelligence platform for Philippine events built with Ytteria Studios; a quantitative systems and execution platform since 2017 with OpenMarket Analysis by BrainrotLabs as its public whole-market research project; and AI document intelligence since 2020.

Builder: Vanessa Dominguez, Product Architect & R&D Lead, Philippines. LinkedIn: [Vanessa Dominguez on LinkedIn](https://www.linkedin.com/in/vandom)

Work I led, from quantitative systems to a point-of-sale used in Philippine stores. The numbers are public where they can be. This is a selection; some work is confidential or still in development.

## Yumi — assistant inside Tinda360 (Bukluran)

Built from scratch at [Bukluran](https://bukluran.com/) — a registered community nonprofit in the Philippines. Yumi is the assistant inside Tinda360, a free offline-first POS app for sari-sari store owners. It runs offline on a budget Android phone (tested on a Samsung Galaxy A06).

Flow: Conversation → Model drafts → App records (confirms, then writes).

- Results in the app today (34.8M Looped MoE, 13.5M active, 39 tools, 37.5 MB, ~21 word-pieces/s on Galaxy A06): blind test 788/900 (87.6%, clearing 113/150 on all six tests); whole-conversation stress 613/739 turns (83%); phone engine matches the reference engine on 233/233 cases
- Results for the next checkpoint / next release (4.99M dense, 53 tools, 5.5 MB, ~76–117 word-pieces/s in ordinary use): blind test 816/900 (90.7%); whole-conversation stress 658/739 (89.0%); several requests in one message 194/250 (77.6%). Not yet in the downloadable app — the app today carries the earlier assistant; speeds are observed in use, not a controlled benchmark
- Lessons: the gap wasn't model size — it was mismatches between training and the real app; hand-written data fixed more than any model-size bump
- Eval hygiene: a near-duplicate filter once inflated a held-out score. Honest tests are non-negotiable.
- Design rule: the model plans; the app runs the store (app handles names, arithmetic, confirmations, and undo)
- Honest limits: still struggles with two tools in one message late in a long chat, and with price what-if questions
- Research paper (29 December 2026): https://tinda360.bukluran.com/research — architecture, training data and blind-test methodology; the same page covers the shipped assistant and the next checkpoint

## Tinda360 — POS and business operations platform (Bukluran)

Point-of-sale and business operations platform, architected since 2021 with the Bukluran engineering team and released into live production in 2026: https://tinda360.bukluran.com/ — flows tested end to end (launch → cart → checkout → shortfall → change → sale done → share → new sale), on a budget phone, offline.

Flow: Browse & cart → Checkout → Sale complete.



## Pulso — collective intelligence for Philippine events (with Ytteria Studios)

Collective intelligence platform for the events that affect daily life in the Philippines — typhoon warnings, peso swings, regional headlines — built with Ytteria Studios to test how hyper-local forecasting holds up on lightweight, self-hosted infrastructure: source-anchored rules, pipelines in English and Filipino, human approvals before publishing or resolving. Live sandbox: https://pulso.fruitlabs.space

Flow: Signals → Rules applied (human approvals) → Probabilities published.

## Client Android apps — published on Google Play

Android apps built by my teams for clients, shipped on Google Play for fast, investor-ready release — [see the current listings](https://play.google.com/store/apps/dev?id=5427334601701821165). This developer account has published apps since 2011, from early personal experiments by individual developers to client work. When a client buys an app out, it is transferred to them. These apps are also listed in [BMN's Builders section](https://bananamedianetwork.com/builders/).

Flow: Client app (built by teams) → Google Play (live listings) → Transferred (on buyout).

## Quantitative systems and execution platform (2017–present)

Product strategy and system architecture for a multi-asset quantitative systems platform (crypto, stocks, forex, commodities): signal generation, backtesting/walk-forward evaluation, and automated execution; a staged delta-neutral strategy in live testing.

## OpenMarket Analysis by BrainrotLabs

Whole-market futures research: every listed futures market on the exchanges BrainrotLabs covers — crypto, commodity and stock perpetuals — with market history from 2017 to today, re-studied every hour. Data is checked against more than one source; a trend counts only after it confirms; every rule is tested against the full history with real-world costs included. The method and a dated progress log are public, including setbacks (servers flagged as crypto mining, a liquidated position after a late entry, drives worn out by hourly re-study, a faster version stopped because it outran the hardware). No return targets; research only, not financial advice.

- Site: https://brainrotlabs.xyz/
- Method: https://brainrotlabs.xyz/method
- Progress log: https://brainrotlabs.xyz/progress

Flow: Collect & verify → Analyse & confirm → Test with costs.

## AI document intelligence and automation (2020–present)

Vanessa Dominguez has led product planning for AI that converts scanned documents and images into usable digital data, reducing repetitive manual data entry.

Flow: Scanned documents → Extraction → Usable data.

## Sulit Co-pilot

Sulit Co-pilot is a B2B e-commerce platform with AI built in. Details are confidential because of the client, so only this high-level description is published here.

## Community, gaming, and privacy products (2015–present)

Vanessa Dominguez has built a portfolio since 2015: a social and community platform shaped by a background in community development and communications (2020–present); an interactive gaming application (2017–present); and a digital privacy application (2015–present).

Last updated: 2027-01-01. Author: Vanessa Dominguez.
