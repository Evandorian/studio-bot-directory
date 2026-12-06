# Studio bot directory

A starter directory for running a creative studio with Grok Bot teammates.

This is the operating model I use at Dorian Media Group. The bots draft and research. I approve anything that gets sent, posted, or spent.

Live example: https://dorianmediagroup.com

## How it works

Read [ARCHITECTURE.md](ARCHITECTURE.md) for the full picture: the Chief of Staff, the specialists, connectors, routines, the approval gate, and the shared box.

The short version: specialists do the work, routines remind and draft, and nothing leaves the studio without my yes.

## The five starter roles

- [Front Desk](roles/front-desk.md): reads inbound texts and voicemails, drafts a reply, and flags anything that needs me. Does not send a reply on its own.
- [Social](roles/social.md): watches what shipped, drafts posts in my voice, and parks them for review. Nothing publishes without a yes.
- [Outbound](roles/outbound.md): finds prospects that match a written ideal customer, researches each one on the public web, and drafts a first message. Nothing sends without a yes.
- [Email](roles/email.md): drafts follow-ups and replies from the work inbox. I send them.
- [SEO](roles/seo.md): turns search demand into content ideas and briefs a writer can use. It does not publish pages on its own.

Each role file includes what the role owns, its inputs, the connectors it needs, a copyable instruction brief, approval rules, an example weekly routine, and a concrete configuration example from how I actually run the bot.

## Routines

[routines/examples.md](routines/examples.md) has four copyable routine prompts:

1. A Monday build log reminder
2. Inbound lead triage, every 2 hours
3. A weekly SEO brief, on Monday
4. A Tuesday social draft

Companion workflow files, with step logic and example output, live in [grok-bot-workflows](https://github.com/Evandorian/grok-bot-workflows).

## Build log

[BUILD_LOG.md](BUILD_LOG.md) is the public record of what shipped. The first entry is December 6, 2026, when this repo went live.

## How to use this

1. Read the architecture, then copy the role briefs into new Grok Bot teammates.
2. Connect only the tools that role needs.
3. Write one rule into every bot: nothing sends, posts, or spends without your approval.
4. Add the routines you actually want, and keep a weekly build log of what shipped and what people can open.

## What this is not

This is not a dump of private prompts, client names, or inbox access. It is a directory you can copy and adapt.

## License

MIT. See [LICENSE](LICENSE).
