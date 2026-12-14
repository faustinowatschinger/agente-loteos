# WhatsApp agent for land-lot inquiries

A production system for a company that sells land lots: an AI agent answers every WhatsApp inquiry that comes in
from the ads, replies with the lot development's real data, qualifies the lead and hands the sales team a lead card
with a temperature and a summary. A web dashboard shows the conversations, the lead cards, the follow-up of every
handed-off lead and the ad numbers.

Live since September 2026, serving three lot developments.

> This repository is a showcase: the code belongs to the project and is not published. Here are the problem, the
> architecture and the technical decisions.

## The problem

The company advertises on Meta and gets a lot of WhatsApp inquiries. Most ask for the price or the location and
never come back; a few are ready to visit the lots. With a small team, the bottleneck wasn't answering but
**knowing who to call first**. They already had a semi-automatic reply, and the complaint was specific: leads went
cold because the bot asked questions before giving any information.

That gives the two rules the system is built on:

1. **Answer first, ask later.** Qualification is woven into the conversation, never an entry form.
2. **The agent doesn't make up business data.** Price, lot sizes, financing and timelines come from a versioned
   commercial data file, not from the model.

## What it does

**Presentation.** The first inquiry gets the sequence the company defined: greeting, video of the development,
description, image cards, invitation, open question and map location. The sequence uses a lock and a mailbox in
Redis: if the lead writes in the middle, the message is parked and answered when the sequence ends, without
repeating the presentation. Each file waits for delivery, and media that Meta rejects is sent again.

**Conversation.** An agent on an OpenAI model with its own prompt and tools:

- `enviar_material`: resends the video or an image card when asked.
- `pasar_al_equipo`: leaves the lead card as a private note in Chatwoot, labels the conversation (`caliente` /
  `tibio` / `frio`), saves the qualification data in Postgres and alerts the right advisor when the lead is warm or
  hot. Cold leads get a card and a label but no alert.

It hands off right away when there is real buying interest (wants to visit, reserve, get a call, or asks about
payment options, down payment or deed) and at the end of every conversation. It doesn't book visits: a person
sets the day and time, with what the lead said written on the card.

**Several developments.** It detects which development each inquiry is about (the `referral` from the Meta ad and
what the person writes; if they name another one, the text wins) and answers with that development's data. The
agent can be switched on or off per development from the dashboard.

**Real messages, not lab ones.**

- 90-second buffer: a burst of messages gets one reply, read in chronological order.
- Voice notes transcribed and images described before they reach the agent, labeled as automatic.
- Replies split into short bubbles by a deterministic splitter: it doesn't cut sentences, leave loose fragments or
  break links.
- Filter for other companies' auto-replies and for system messages.
- Agent switch per conversation, per development and global, from the dashboard: when a person takes over the
  chat, the agent goes quiet.
- It can choose not to reply: an acknowledgment after a goodbye stays unanswered.

**After the hand-off.** The advisor gets the alert with buttons (*Agendó*, *No contestó*, *Lo está pensando*,
*No sirve*), and seven days later a second message asks how it went (*Compró*, *Reservó*, *Todavía no*). Each tap
moves the lead along the follow-up stages, from contacted to visit, reservation and sale. If the lead writes again
while their follow-up is open, the agent doesn't restart the conversation: it adds the new information to the card
and answers according to the follow-up state.

**Rescue.** Leads who got the presentation and didn't answer get one more message about 3 hours later, inside
WhatsApp's 24-hour window and during daytime hours. Leads who wrote and then went quiet get one too.

## Architecture

```mermaid
flowchart LR
    Ads["Meta ads<br/>(click to WhatsApp)"] --> WA["WhatsApp<br/>Cloud API"]
    WA <--> CW["Chatwoot<br/>inbox, notes, labels"]
    CW -- webhook --> N8N

    subgraph N8N["n8n: main workflow"]
        direction TB
        F["Filters<br/>system, bots, agent switch"] --> B["90 s buffer<br/>Redis"]
        B --> P{"First<br/>inquiry?"}
        P -- yes --> SEQ["Presentation sequence<br/>video, image cards, map"]
        P -- no --> AG["Agent<br/>OpenAI + tools"]
        AG --> DIV["Bubble splitter<br/>deterministic"]
    end

    B -- "audio / image" --> OAI["OpenAI<br/>transcription and vision"]
    AG --> T1["Tool: enviar_material"]
    AG --> T2["Tool: pasar_al_equipo"]
    SEQ --> CW
    DIV --> CW
    T1 --> CW
    T2 -- "private note + labels" --> CW
    T2 --> PG[("Postgres<br/>lead cards and follow-up")]
    T2 --> AV["Advisor alert<br/>template with buttons"]
    AV --> CW
    CRON["Scheduled follow-up<br/>reminders and check-ins"] --> PG
    CRON --> CW
    FU["Rescue<br/>~3 h"] --> CW

    PG --> DASH["Web dashboard<br/>Next.js"]
    CW --> DASH
    MKT["Meta Marketing API<br/>read-only"] --> DASH
    DASH -- "metrics API<br/>no personal data" --> HQ["FW Labs<br/>central dashboard"]
```

Everything runs on a dedicated server defined in a single `docker-compose`; workflows and credentials are deployed
with scripts. Only the reverse proxy exposes ports to the internet; n8n, Chatwoot and the dashboard are reached
over a private VPN.

## Stack

| Layer | Technology |
|---|---|
| Channel | WhatsApp Cloud API (Meta's official API), approved templates with buttons |
| Inbox | Chatwoot 4.16 (pinned version: media sending is verified against it) |
| Orchestration | n8n 2.10: main workflow, tools as sub-workflows, follow-up, rescue and reset |
| Model | OpenAI chat model; transcription and vision for voice notes and images |
| State | Redis (buffer, locks, alert dedupe) and Postgres (memory, lead cards, follow-up) |
| Dashboard | Next.js 16 + React 19, Tailwind, its own session; reads Chatwoot, Postgres and the Meta Marketing API |
| Infra | Docker Compose, Traefik with TLS, admin access over VPN, daily database backups |
| Generation | Workflows are generated with Python from a versioned source |

## Decisions that matter

- **Workflows generated, not drawn.** A Python generator builds the n8n JSON from the prompt, the commercial data
  and the rules. That lets the graph be tested before deploying and makes every deploy reproducible. The versioned
  source is the authority: any live change is brought back into it.
- **Tests at three levels.** A deterministic suite for structure and rules (splitter, silence, filler phrases,
  hand-off triggers; close to 800 checks); nodes executed on the same n8n image as production against a throwaway
  Postgres; and simulated conversations against the real model, where a second model plays the lead with 30
  personas (the haggler, the one who asks if it's a bot, the one who answers in single words). The dashboard and
  the monitor have their own test suites.
- **Fail loudly.** If the hand-off tool can't write the lead card it returns `ok: false`, and the agent doesn't tell
  the lead the team has it. Chatwoot writes have retries and every write has its own error handling, so one failure
  doesn't take down the others. A monitor compares the deployed graph against a contract and checks that lead cards
  keep being written.
- **Model chosen by measured cost.** It moved from `gpt-4o` to `gpt-5-mini` after measuring tokens per conversation
  in simulation, with behavior validated against the same scenarios.
- **Decisions from data.** Alerts for cold leads were turned off after the follow-up data showed none of them
  reached a visit.
- **The metrics API is pull-only and has no personal data.** The dashboard runs on the project's server and stores
  no FW Labs credentials: the central dashboard asks for counts and averages, never messages, names or phone numbers.

## What changed

- Every inquiry gets an answer with the development's information, at night and on weekends too, with a steady
  response time.
- The team no longer reads every conversation: it gets only the handed-off ones, with temperature, summary, what
  the lead asked and what was left unanswered.
- What happens after the alert is recorded: button-based follow-up turns a loose WhatsApp chat into a funnel that
  can be measured.
- Adding a new development means loading its data, its material and its text, then regenerating, not rebuilding
  the agent.

## My role

Design, build and operation end to end: discovery with the company, the agent's prompt and rules, the workflow
generator, the dashboard, the server infrastructure, deploys and monitoring. Every change comes from reading real
conversations and is tested in simulation before it reaches production.

Faustino Watschinger · [FW Labs](https://fwlabsllc.com)

## Screenshots

Dashboard running locally against a simulated inbox and a throwaway Postgres: contacts, numbers and developments
are test data, and the branding is neutralized.

**Conversations**: every inquiry with temperature, development and area, and the agent switch.

![Conversations](assets/panel-conversaciones.png)

**Follow-up**: the funnel of handed-off leads, fed by the advisors' buttons.

![Follow-up](assets/panel-seguimiento.png)

**Numbers**: inquiries, temperature and split by development for the chosen period.

![Numbers](assets/panel-numeros.png)

**Hand-offs**: who receives the alerts for each development (now part of the Settings tab).

![Hand-offs](assets/panel-derivaciones.png)
