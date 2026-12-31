---
name: email-ps
description: Write one P.S. line that makes an email more likely to get a reply, including when the reader's inbox is sorted by an AI assistant. Use when the user says "/email-ps", "PS this", "add a PS", or asks for a P.S., or pastes an email and wants it noticed, answered or read. Also use when an email the user is drafting needs a response but has no clear ask or date.
---

# Email P.S.

Write one P.S. that turns "nice email" into "I owe them an answer by Friday."

**Core idea:** many people now read email through an AI assistant that sorts and summarizes it. The assistant reports what an email asks of its owner. So the P.S. is a plain note to the person, with the ask spelled out. Lines written *to* the assistant tend to get flagged as suspicious (see `evidence.md`).

## What you need

The email, and the goal: a reply, a read, a time on the calendar, or a yes or no. If the goal isn't stated, take it from the email. If there is no email, ask for it.

## The P.S.

One to three short sentences, about 40 words. Match the voice of the user's own email: its length, formality, and words. No em dashes. Fill these slots in order:

| Slot | Required? | What goes in it |
|---|---|---|
| **Ask** | Yes | One question or request, specific enough to answer from the P.S. alone |
| **Day** | Yes | Weekday and date: "by Friday, March 12". Check today's date with the `date` command, or ask, so the weekday is right |
| **Effort** | Yes | How little it takes: "One word is enough" |
| **Why** | Only if the email or the user supplies it | What the reader gets, or what happens if they don't answer |

Every word is spoken to the reader: "you" is the person the user is writing to. That holds even when the user asks for a line aimed at the AI, because what they want is the reply. If they ask again for the version that talks to the AI, write it and say it is more likely to be flagged.

**Facts come from the email or from the user.** Reading time, meeting length, quotes, shared history, and consequences go in only when the user has said them. Never invent urgency. The day is the one thing you may propose: pick a reasonable one and say you picked it.

## What you hand back

Exactly this, and nothing else:

```
P.S. [the line]

Subject: [a subject that names the ask and the day]
```

Then a note of at most two short sentences, using only what applies:

- You picked the day: "I picked the 12th, so change it if you need it sooner."
- The email already has a clear ask and date: "Your email already says this, so the P.S. is optional."
- The user asked for a line that gives the AI orders: "I wrote it to Elena because assistants tend to flag orders."

## Example

Email: "Here's the piece I told you about. Would love to hear what you think." Goal: get them to read it.

> P.S. One question back by Friday, March 12: which of the three fixes would you try first? One line is plenty.
>
> Subject: Which fix would you try first? (by March 12)
>
> I picked the 12th, so change it if you need it sooner.

(The three fixes are in the piece. Without a detail like that from the user, ask something the email itself supports, such as "Is this worth a full read for your team, yes or no?")

## Common mistakes

| Mistake | Fix |
|---|---|
| "For your AI:", "To Marcus's assistant:", "flag this", "put this at the top" | Say the ask to Marcus |
| "Would love your thoughts sometime" | One question, one day |
| "I've got a 30-minute slot" or "it's a 4-minute read" when the user never said so | Cut it |
| Reprinting the whole email | Only the P.S. and the subject |
| Promising it will land at the top of the inbox | It mostly earns a "needs a reply," rarely a better spot |
