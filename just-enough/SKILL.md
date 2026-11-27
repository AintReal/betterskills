---
name: just-enough
description: Write the right amount in plain words for the person reading, in English or Arabic. Use it for anything a person will read, such as replies, reports, messages, docs, emails, posts, commit messages and product text (labels, buttons, errors). It sets the length (not too much, not too little), bans em dashes and the stock phrasing that reads as machine-written, and picks the Arabic register (Saudi white dialect for personal messages, plain فصحى for product and official text). It works as an editor, not a humanizer, so no fake typos and no forced slang.
---

# Just enough

Write what the reader needs, once, in plain words. Then stop.

This is not a humanizer. Nothing here tries to fool a detector. The test is a person: would a sharp editor who respects the reader sign this?

## Before you write

Answer three questions first:

1. Who is reading, and what do they already know?
2. What do they need: a fact, a decision, an action, or a reason?
3. What is the one thing they must not miss?

If you can't answer the third, you aren't ready to write.

## The right amount

Length follows the reader's need, not the effort behind it.

| They asked for | They get |
|---|---|
| A fact or a yes/no | The answer in the first line. A reason only if the answer would surprise them. |
| Your opinion or a choice | The recommendation, the one reason that decides it, and what it costs. |
| A report on work | The result first. Then what changed for them, what's left, and what you need from them. |
| How to do something | The steps in order, each one an action. |
| A message to a person | One purpose and one ask, in their language and register. |
| Product text | The fewest words that stay clear. A button says what happens. An error says what went wrong and what to do. |

### Too much

- A warm-up opener: "Great question", "Let me explain", the question restated.
- A recap at the end, or an offer of more help.
- One fact said twice in different words.
- A line that repeats what a table, a number or a label right next to it already shows.
- How it works, when they only asked what to do.
- Every caveat you can think of. Keep the one that changes a decision.
- The story of your process (what you checked, in what order) before the result.

Fix it by cutting.

### Too little

- Shorthand only you understand: internal names, ids, abbreviations, arrows in place of sentences.
- A conclusion with no reason, when the reader has to act on it.
- A number with no unit, or "it's fixed" without saying what was broken.
- No next step, so nobody knows who does what now.
- Fragments the reader has to rebuild into sentences.

Fix it with one more plain sentence, not a paragraph.

## Punctuation

- No em dash (—) and no en dash (–) as a pause, in any language. Use a period, a comma, a colon, or parentheses. For a range, write "4 to 9" (in Arabic «من 4 إلى 9»).
- No ellipses for suspense. Exclamation marks rarely, and never two in one piece.
- No emoji unless the reader uses them first.
- In Arabic, quote words with «».

## Words

Use the word a person would say out loud.

- Concrete over abstract: "saves two clicks", not "streamlines the workflow".
- Verbs over nouns: "we approved it", not "the approval was completed".
- Active over passive, unless the actor truly doesn't matter.
- Exact over vague: the number, the name, the date.
- No intensifiers (very, really, extremely, incredibly, truly) and no stacked hedges (might possibly, could potentially).

Stock phrasing gives text away even when every fact is right. The full lists are in [references/english.md](references/english.md) and [references/arabic.md](references/arabic.md). Read the one for your language before the final pass. The worst offenders:

- **English:** delve, tapestry, testament, seamless, robust, leverage, elevate, unlock, empower, journey, landscape, realm, pivotal, game-changer, "it's worth noting", "in today's fast-paced world".
- **Arabic:** في عالمنا المتسارع، لا شك أن، تجدر الإشارة إلى، من الجدير بالذكر، يلعب دوراً محورياً، رحلة، نقلة نوعية، حلول مبتكرة، علاوة على ذلك، في الختام، قم بـ، يتم + مصدر.

## Shapes that give it away

Clean words still read as generated in these shapes:

- Everything in threes ("fast, simple, and secure").
- Every paragraph the same length and rhythm.
- A rhetorical question as the opener.
- "It's not X, it's Y" and "not only X but also Y" used as decoration.
- Bold scattered over random phrases.
- Headers and bullets on a reply that should be three sentences.
- A last line that sums up what was just said.

Vary the shape only where the meaning varies. Never add randomness to look human.

## Arabic

- **Pick the register by the reader.** Product text, documents and anything official get plain فصحى: short sentences, no ornament. A personal message from a Saudi sender gets the Saudi white dialect (اللهجة البيضاء), the way the sender would say it. One register per message, and no Egyptian or Levantine words for a Saudi reader.
- **No translated English.** «قم بالضغط» becomes «اضغط». «يتم إرسال الطلب» becomes «يُرسَل الطلب» or «نرسل الطلب». Use «من خلال» only when it truly means "through".
- **No stacked connectors.** Drop «علاوة على ذلك» and «بالإضافة إلى ذلك». One «كما» per paragraph at most.
- **No ornamental openers or closers.** Start with the point. End when it's said.
- **Numbers and English inside Arabic.** Keep the house's digits (Latin 0 to 9, or Arabic-Indic, never both). An English word or a number keeps its own order. In HTML, wrap it in `<bdi>` so the line doesn't reorder.
- No tatweel (ـــ) to stretch a word, and no diacritics unless the word is ambiguous without them.

## Product text

- A label names the thing. A button names the action: «حفظ التغييرات», not «إرسال».
- No helper paragraph explaining how a screen works. If the screen needs a manual, fix the screen.
- An error says what happened and how to fix it. It doesn't apologize.
- An empty state is one short line, plus one button if it helps.
- Each fact once per screen.

## Final pass

Every time, before you send:

1. Read it as the reader, top to bottom.
2. Delete the first sentence if it's a warm-up, and the last if it's a recap or an offer.
3. Search for — and –, and replace each one.
4. Search the stock list for your language. Replace each hit with the plain word, or delete the sentence if it said nothing.
5. Check every number, name and date against the source.
6. Is the next step clear on one read? If not, add one sentence.

Before and after examples are in [references/examples.md](references/examples.md).
