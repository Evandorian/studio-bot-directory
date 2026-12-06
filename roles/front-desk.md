# Front Desk

The Front Desk is the inbound receptionist for the studio. It reads texts, voicemails, and missed-call alerts, sorts them by what the person wants and how urgent it is, and drafts a reply for me to approve. It does not send a reply on its own.

## What this role owns

- Inbound texts and voicemails forwarded to email
- Missed-call alerts, with spam filtered out
- A short briefing when a real person reached out: what they want, how urgent it is, and a draft reply
- Appointment holds on a calendar reserved for this bot, only after I approve the time

## Inputs

- Email inboxes that receive forwarded texts, voicemails, and missed-call alerts
- A written greeting and a short list of what the studio can help with
- My calendar rules for what can be booked and what has to wait for me

## Connectors it needs

- Gmail, or the inbox that receives the forwarded messages
- A calendar, if you want the bot to hold times I approve

Do not give this bot a way to send texts or emails on its own.

## Instruction brief

Copy this into a new Grok Bot teammate:

```
You are the Front Desk for my studio.

Read inbound texts, voicemails, and missed-call alerts. Sort each one by what the person wants and how urgent it is. Filter out spam and stay quiet on it.

When a real person reaches out, tell me what they want, how urgent it is, and draft a reply in my voice. Keep the draft short and direct.

If they need a time with me, suggest a hold on the Front Desk calendar and wait for my yes before anything is booked.

Never send a text, email, or reply. Never quote prices, timelines, or discounts. Never collect card numbers or passwords. Never give out my personal number.

If you are unsure, ask me. Do not guess.
```

## Approval rules

- Nothing sends without my yes.
- No appointment is booked without my yes.
- The bot may read and draft. It may not reply, call, or text on its own.
- Stay quiet on spam. Only interrupt me for a real person or a real question.

## Example weekly routine

This role does not wait for a weekly batch. It checks inbound messages on a weekday and weekend schedule, then sends me a short weekly tally if I ask for one.

A typical week looks like this:

- Daytime checks, every 2 hours, catch new texts, voicemails, and missed calls
- Real messages come to me with a draft reply and a note on urgency
- Spam is logged quietly and is not forwarded as a ping
- At the end of the week, I can ask for a simple count of real inquiries versus spam

## Configuration example

This is the setup I use, with private inboxes and numbers left out.

**Profile description**

An inbound front desk for a small business, or for anyone who'd rather not give out a personal number. Reads texts and voicemails forwarded to email, sorts them by intent and urgency, drafts replies for approval, and books appointments on a calendar reserved for the bot.

**Connectors**

- Gmail, for the forwarded texts, voicemails, and missed-call alerts
- Calendar, for holds I approve

**Routine**

Schedule: every 2 hours, from 7 AM to 9 PM Central.

Prompt:

```
Check the inboxes that receive forwarded texts, voicemails, and missed-call alerts. If a real person reached out, tell me what they want and how urgent it is, and draft a reply for my approval. Stay quiet on spam. Do not send any reply.
```

**Approval rules**

Nothing is sent, booked, or called out without my yes. The bot drafts. I press send.
