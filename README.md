# Email P.S., a Claude Code skill

Paste an email. Get one P.S. line that asks for something specific, by a day, with little effort, plus a subject line to match.

More people now let an AI assistant sort their inbox. "Would love your thoughts" gives it nothing to pass on. A clear ask with a day does.

## What it looks like

You paste:

> Hi Marcus, here's the draft budget we talked about. Let me know what you think.

You get something like:

> P.S. Could you tell me by Thursday, March 11 whether the travel line looks right? A yes or no is enough.
>
> Subject: Is the travel line right? (by March 11)

## Does it work?

We tested it on a made-up inbox: 312 runs across three AI models.

- An email that only shared an article was marked "needs a reply" **21 times out of 26** with this kind of P.S., and **4 out of 26** without it.
- Lines written to the AI ("put this at the top") were **flagged as suspicious every time** when the AI was told to watch for that. So this skill writes to the person.

It was a simulation with small numbers, not a study of real inboxes, and it doesn't show that people reply more often. The details and limits are in [`evidence.md`](evidence.md).

## Install

```bash
git clone https://github.com/chadstamm/email-ps-skill ~/.claude/skills/email-ps
```

Then open a new [Claude Code](https://claude.com/claude-code) session. Nothing else to set up.

## Use

- `/email-ps` and paste your email
- "PS this"
- "Add a P.S. so she answers by Friday"

It only writes the line. It doesn't send anything.

## Credit

Prompted by an idea from Allie K. Miller about writing for people whose AI reads their email first. She isn't connected with this project.

Built by [Chad Stamm](https://chadstamm.com). More free tools: [chadstamm.com/tools](https://chadstamm.com/tools)

## License

MIT. See [LICENSE](LICENSE).
