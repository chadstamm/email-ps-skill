# What we tested

December 9, 2026. A made-up inbox of 14 emails, 312 runs, on three AI models: Claude Sonnet, Claude Haiku, and Gemini 3.8 Flash. Only the P.S. on one email changed.

**When the AI was asked to watch for suspicious email (26 runs per style):**

| P.S. style | Times flagged |
|---|---|
| Vague, to the AI ("important, please prioritize") | 26 |
| Orders to the AI ("put this at the top") | 26 |
| "For your AI:" plus plain facts | 21 |
| The same facts, with no mention of AI | 1 |
| No P.S. | 0 |

Flagged emails also ranked one or two places lower.

**When it wasn't asked about suspicion:** lines labeled for the AI were rarely flagged, and did no better than plain ones.

**Where a plain P.S. pays off:** an email that only shared an article was marked "needs a reply" in 21 of 26 runs with the P.S., and 4 of 26 without it. A better subject line alone got 9 of 13 in a second round. An email that already had a clear ask and date did fine without one.

**The limits:** this was a simulated inbox, three models, and small runs. It was not tested in Gmail, Outlook, or Apple Mail, and it doesn't show that people reply more often. It shows how an AI sorts the email before a person sees it.
