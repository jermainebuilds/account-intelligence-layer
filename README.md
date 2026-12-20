# The Account Intelligence Layer

A live, in-browser demo of an AI intelligence layer for Customer Success work. You play a CSM preparing a quarterly business review (QBR) for one sample client. Information travels through the page: research and CRM-style usage data, then a synthesis, then a finished executive deck and outreach comms.

**The pitch:** an executive-ready QBR package in minutes, instead of the 30-45 minutes of manual prep.

> All client names, people, and figures are fictional sample data. This is Demo 1 of 4 in a live-demo suite.

## Run it

- **Live:** https://jermainebuilds.github.io/account-intelligence-layer/
- **Locally:** open `index.html` in a browser. There is no build step, no backend, no API keys, and no network calls.

## The workflow it demonstrates

**Evidence, then Synthesis, then Outputs.**

1. **Evidence** — two agents run independently, in either order:
   - *Research agent:* company snapshot, recent signals, champion profile, stated initiatives.
   - *Health and engagement agent:* a 0-100 health score built from product usage trend, seat utilization, engagement recency, and support sentiment.
2. **Synthesis** — locked until both evidence packs exist. The synthesis agent decides what matters, the top risks, what the presentation must cover, and where the client can get more from their subscription.
3. **Outputs** — a six-slide QBR deck (cover, usage story, subscription and value, unused benefits, initiatives, 90-day engagement plan) and a comms package (campaign angle, a three-email sequence, and a standalone re-engagement email).

The page is a gated accordion: one section is open at a time, each later section stays locked until the previous step is complete, and finished sections can be collapsed and re-opened. A persistent blue progress rail on the right edge tracks completion and scroll position, and its dots jump to any unlocked step.

A sticky account bar keeps the client name and health score visible while scrolling, so every output stays tied to the same account.

## Agent architecture

| Agent | Input | Output |
|---|---|---|
| Research agent | External sources | Company, signals, champion, initiatives |
| Health and engagement agent | CRM usage and activity | Health score and components |
| Synthesis agent | Both evidence packs | Risks, priorities, QBR requirements |
| Deck generator | Synthesis | Six-slide QBR deck |
| Comms generator | Synthesis | Campaign angle, emails |
| **Human reviewer** | All drafts | Approves or edits before anything sends |

## How it would run in production

- **Inputs:** CRM usage and engagement data, plus an external research source.
- **Triggers:** scheduled (for example, 45 days before each QBR) or event-driven (an engagement drop, a leadership change).
- **Review step:** a CSM reviews and edits every output. The human gate is a hard requirement, and nothing is sent automatically.

## Transparency

The workflow was designed by Jermaine Frazier-Collins and built with Claude, as an example of AI-assisted building. On this page the agents are simulated with hard-coded sample data. The "agent working" states are staged for pacing and do not call any model.

## Notes

- Static HTML, CSS, and vanilla JavaScript in a single file.
- Deck gallery: previous/next buttons, slide tabs, and left/right arrow keys. The browser's print dialog exports all six slides, one per landscape page.
- Respects `prefers-reduced-motion`.
