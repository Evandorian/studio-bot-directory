# Architecture

This is how the Grok Bot team runs my studio. The Chief of Staff coordinates. Specialists do the work. Everything that would leave the studio passes through an approval gate. I am the only one who says yes.

The five starter roles in this repo are Front Desk, Social, Outbound, Email, and SEO. I also run other specialists around them. The pattern is the same for all of them.

## How the pieces fit

```mermaid
flowchart TD
  Owner[Owner]
  CoS[Chief of Staff]
  Box[Shared box]
  Gate[Approval gate]

  subgraph Specialists
    FrontDesk[Front Desk]
    Social[Social]
    Outbound[Outbound]
    Email[Email]
    SEO[SEO]
  end

  subgraph Connectors
    Inbox[Email and voice inbox]
    Channels[X and listings]
    Mail[Outbound mail tool]
    Search[Search Console and the live site]
    Calendar[Calendar]
  end

  Owner -->|asks and decides| CoS
  CoS -->|assigns work| Specialists
  Specialists -->|drafts and research| Gate
  Gate -->|nothing leaves without a yes| Owner

  FrontDesk --- Inbox
  FrontDesk --- Calendar
  Social --- Channels
  Outbound --- Mail
  Email --- Inbox
  SEO --- Search

  Box -.->|files and working state| Specialists
  Box -.-> CoS
```

## Chief of Staff

The Chief of Staff is the coordinator, not a specialist. It keeps track of the other bots, hands work to the right one, and pulls me in when a decision is needed. It does not bypass the approval gate. If something would be sent, posted, booked, or spent, it still waits for my yes.

## Specialists

Each specialist has one job, a short instruction brief, and only the connectors that job needs.

- [Front Desk](roles/front-desk.md) reads inbound texts and voicemails, and drafts replies
- [Social](roles/social.md) drafts posts in my voice and parks them for review
- [Outbound](roles/outbound.md) researches prospects and drafts first messages
- [Email](roles/email.md) works the inbox and drafts replies
- [SEO](roles/seo.md) turns search demand into briefs a writer can use

They do not publish, send, or spend on their own.

## Connectors

Connect only what the role needs.

- Front Desk: the inbox that receives forwarded texts and voicemails, plus a calendar for holds I approve
- Social: the channels I actually post on, used for drafts first
- Outbound: the public web for research, and an outbound mail tool used only after approval
- Email: the work inbox
- SEO: the live site, and Search Console when I want query data

A connector is not permission to act. It is a way to read, draft, or, after a yes, complete a step I already approved.

## Routines

Routines are schedules and listeners. A schedule runs at a set time, such as a Monday search report or a Tuesday social draft. A listener watches for a new inbound message or a missed call and, if it is real, drafts a briefing.

Examples are in [routines/examples.md](routines/examples.md). A routine may remind, research, and draft. It may not send, post, book, or spend.

## Approval gate

This is the hard rule for every bot and every routine:

- Nothing sends without my yes.
- Nothing publishes or gets scheduled without my yes on the exact text.
- Nothing is booked or spent without my yes.
- If I change the wording, that is a new draft and needs a new yes.
- If I discard a draft, it is not sent and it is not retried unless I ask.

The bots do the research and the first draft. I make the call.

## Shared box

The bots share one persistent box. Files, notes, and working state stay there, so a specialist can pick up a brief, a list, or a draft without starting from nothing.

The box is a workbench, not an outbound channel. Sharing a box does not let a bot email, post, or publish on its own. That still goes through the approval gate.
