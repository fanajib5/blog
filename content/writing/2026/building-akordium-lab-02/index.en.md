---
title: "Building Akordium Lab #2: The Actual First Month"
description: "A month-two note from building Akordium Lab: schedule slips into early December, ebook and article progress, and what needs fixing."
author: "Faiq Najib Al-Aziz"
date: 2026-11-26
lastmod: 2026-12-02
draft: false
toc: true
comments: true
images:
  - og.png
tags:
  - akordium
  - building-in-public
  - bisnis
pillar: "akordium"
series: "building-akordium-lab"
series_part: 2
---

> **Date note:** Initially drafted on November 26, 2026 and updated on December 2, 2026 to reflect the actual release schedule through early December.

In [BAL #1](/en/writing/2026/building-akordium-lab-01/), I promised a monthly report with a fixed format: content vs. plan, product progress, metrics, one mistake, and one decision. This is the first report after the 12-week calendar actually started moving. The numbers are still small, so I am recording things as they happened to compare next month.

## Content vs. Plan

Here is the October-November roadmap schedule alongside what actually shipped through early December:

| Item                   | Schedule | Outcome                                  |
| ---------------------- | -------- | ---------------------------------------- |
| AI-1 Workflow AI       | Oct 13   | Published Oct 25 (12 days late)          |
| GPS-3 Decode Packet    | Oct 14   | Published Oct 25 (11 days late)          |
| GPS-4 TimescaleDB      | Oct 28   | Published Dec 2 (5 weeks late)           |
| AI-2 Apps Script       | Nov 10   | Published Dec 2 (3 weeks late)           |
| GPS-5 Geofencing       | Nov 11   | Published Dec 2 (3 weeks late)           |
| OPS-1 Modular Monolith | Nov 24   | Published Dec 2 (8 days late)            |
| GPS-6 Dashboard        | Nov 25   | Published Dec 2 (7 days late)            |

On the calendar, the October-November batch slipped badly. The drafts for all six GPS chapters, AI-2, and OPS-1 were actually written back in September, but they stayed in draft while I went through English localizations, style revisions, and an anti-slop audit before finally flipping them together in early December.

Outside those seven scheduled slots, a few other pieces still shipped across October and November:

- **najib.id**: `BAL #1` went live on October 9 together with English versions of the 2026 articles, followed by a new post on [Real-Time GPS Pipeline Reliability](/en/writing/2026/realtime-pipeline-reliability/) on November 11. On the site side, I added a newsletter signup card (Web3Forms), a series index, plus `llms.txt` and JSON outputs.
- **akordium.id**: four fleet and logistics business articles went live on November 11, with the remaining two (`Fleet Dashboards` and `Fleet-System Pilot Checklist`) following in early December once their technical counterparts were out.

## Product Progress

**DukunGPS**: still parked at Phase 0. No product code has been opened to a public repository yet because the past two months went into client work, polishing the GPS tutorial series, and building the Akordium Lab content foundation.

**GPS series as a product pipeline**: all six technical articles are now live on the blog. On the derivative assets, the compiled ebook manuscript (78 KB, 6 chapters + 2 appendices) and v1 PDF with cover (429 KB) are generated, and the companion `gps-backend` repository (Go, pgx, Redis, Docker Compose) is assembled locally. What remains is the dedicated download page, wiring the lead magnet into the newsletter flow, and pushing the example repository to GitHub.

## Metrics

| Metric                                 | 12-Month Target | Current Value                                    |
| -------------------------------------- | --------------- | ------------------------------------------------ |
| Newsletter subscribers                 | 50              | 0 (signup box added Oct 12)                      |
| GPS keyword rankings (pages 1-2)       | 3 keywords      | Not in top 20 yet (series just finished)         |
| Organic traffic to writing/            | growing         | Not tracked routinely yet (baseline next month)  |
| Leads mentioning "read the blog first" | ≥1              | 0 (none from articles yet)                       |

## Mistakes This Month

Keeping finished drafts in holding too long for polish. The GPS series and supporting articles were already written in September, yet their release slipped because I stacked prose audits, style edits, and site changes in front of flipping `draft: false`. As a result, the weekly cadence I committed to in BAL #1 had gaps longer than two weeks.

The lesson is straightforward: site audits and template cleanups should not block scheduled articles whose technical claims are already verified. Ship on schedule, then refine in smaller passes.

## Key Decisions

1. **Enforce measurement context across technical claims**: every performance number in the 2026 posts now carries its test scope, or gets rewritten around constraints without guessed benchmarks.
2. **Split audiences and add agent-friendly outputs**: added `llms.txt` and JSON page output on the blog while keeping `akordium.id` business guides separate from `najib.id` tutorials.
3. **Separate the ebook release from the DukunGPS repo launch**: I am targeting the GPS ebook compilation as a lead magnet in the second week of December without waiting for the DukunGPS core to be ready.

---

Writing the second report honestly still takes effort when the schedule slipped. Next month I will write the third report after the GPS ebook release and pick the next track: message queues, an API layer, or deployment.

If you are also building something and want to keep each other accountable, [get in touch](/en/contact/). You can follow the next report via [RSS](/en/writing/index.xml).

Cheers.
