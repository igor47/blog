---
title: Help Me Keep Score
date: 2026-12-19
slug: tyromancers-reviewing
description: |
  I'm building a site that tracks whether the predictions people make on podcasts come true. A model pulls the predictions out of transcripts, and I need people to check its work. Here is how to do that.
draft: true
---

I'm building [Tyromancers](https://tyromancers.org), a site that keeps score on public figures.
People go on podcasts and make confident predictions about elections, markets, wars, and AI.
Then nobody checks.
I'd like to check.

The pipeline goes like this: transcribe the episode, have a model pull out every prediction, work out who said each one, and later look at the news to see whether it came true.
Every step but the first is a judgement call made by a language model, and language models are confidently wrong some of the time.
Putting a prediction in the mouth of someone who never made it is the worst thing this site could do.

So I need people to check the model's work, and that is what this post is about.
If I've sent you here, you probably have a login already.
If you'd like one, ask me.

## What you'll be doing

You'll look at one card at a time.
Each card is something the model thinks is a prediction: a quote from the transcript, and the model's restatement of it as a claim that could be checked later.
You decide whether it really is one.

![A pending card: the claim, the quote it came from, when it resolves, the model's suggestion, and the buttons](/images/tyromancers-reviewing/card.png)

From the top: the claim as the model restated it, the quote it came from, what would settle it, a second model's suggestion, and four buttons along the bottom.
The letter is the voice the transcript assigned to the speaker.
Once someone has worked out who that voice is, the name appears next to it, marked "proposed" while it is still a model's guess.
You can click it to see or fix that.

Most of the time this takes ten or twenty seconds.
There are keyboard shortcuts, and after the first dozen cards you'll stop reaching for the mouse.

You are not checking whether the prediction came true.
That comes later, and it's a different job.
You are only checking that this person made this prediction.

## The one question

**Did the speaker, in their own voice, say something will or won't happen, in a way that later events could prove right or wrong?**

That question has two honest answers, and the card has four buttons, because two more things come up all the time.

- **Accept** (`a`). Yes, they predicted this, and it belongs on the site.
- **Reject** (`r`). No, by the rules this is not a prediction. Reject asks you which rule, and the little `?` beside the list shows every rule in full.
- **Shelve** (`s`). Yes, they predicted this, but it isn't worth a reader's time: it's minor, or said in passing, or you can't tell what was meant without hearing the whole conversation.
- **Skip** (`n`). You don't know. The card moves out of your way and waits under a "Skipped" tab.

![Reject opens a list of reasons, with the rules behind the question mark](/images/tyromancers-reviewing/reject.png)

The difference between Reject and Shelve matters more than it looks.
Your answers are how I grade the models, and the models are graded on the rules, not on taste.
"OpenAI's most likely IPO", dropped into a sentence about something else, is a prediction.
I don't want it on anyone's page, but if I reject it I'm teaching the machine that it was wrong to notice.
So: Reject means the model broke a rule. Shelve means the model was right and I'm being picky.

Skip is not a cop-out.
A real prediction that never gets published costs almost nothing, and a wrong one that gets published makes the whole site less trustworthy, so I would much rather you skip a card than guess.
The cards people skip are also the ones that show me where the rules are unclear.

## Things that count

Predictions don't have to announce themselves.
All of these count:

- **The obvious kind.** "I think the Fed cuts twice next year."
- **Confident claims that aren't phrased as predictions.** "There is no way rates stay here through the summer." "She is not going to be the nominee."
- **Hedged, but leaning.** "Probably", "I'd guess" and "I would be shocked if not" tell you how sure the speaker is. They are not a reason to throw the claim out.
- **Conditional.** "If they invade, the sanctions will not hold." If they never invade, the prediction is void and counts neither for nor against anyone.
- **Promises about public outcomes.** "We will ship it this year."

## Things that don't

This is where the model goes wrong most often, and where you'll earn your keep.
There are twelve reasons on the list.
These are the ones that come up constantly:

**The past and the present.**
"They are losing this war" is an assessment, however contested.
In one episode a CEO is asked whether a project is still going and says yes, it's continuing.
The model called that a prediction that the project will continue.
It is an answer about today.

**Bare possibility.**
Could, might, may, maybe.
The speaker has to lean, not merely allow.
One guest said a number could reach 99% by the end of the year if things sped up aggressively.
That is a scenario he thinks is possible, not one he is calling.

**Hypotheticals.**
A host says "let's imagine the government offered a prize," and the guest says what would happen.
Nobody has committed to anything that will be observed.
The same goes for a debater who says "for the sake of argument".

**Too vague to be wrong.**
The test is whether you can name something observable that would make the claim false.
"They are going to crush it" fails the test.
So does "AI will drive tremendous growth", and so does "that problem will be worked on for a long time".
"That company will not exist in five years" passes.

![A card where the model suggests rejecting the claim as vague: nothing could show how someone 'will be remembered' in fifty years](/images/tyromancers-reviewing/vague.png)

**Someone else's prediction.**
"Goldman is calling for a recession" is a report.
It becomes the speaker's own only if they sign on: "and I think that's right."
A clip is different.
When a news show plays tape of a senator making a prediction, that is the senator's own voice and the senator's own prediction, whether or not the hosts agree with it.
Accept it; it will be credited to the person on the tape.

**Jokes and banter.**
Podcast hosts tease each other and sign off with gags.
If a number gets shouted over the outro music followed by "not investment advice", it probably isn't a price target.

The other six are rarer: hopes and oughts ("the Fed should cut"), general laws ("empires always overreach"), questions, advice and personal plans, things that are scheduled anyway, and advertising.

## Duplicates

People repeat themselves, especially on shows that open with a teaser clip of the best moment.
If the same speaker makes the same claim twice in an episode, we keep the clearest one and mark the other as a duplicate of it.
Open "Duplicate of…" on the card, pick the one it repeats, and mark it.

## Does the claim match the quote?

The quote is always real.
Code checks that those exact words are in the transcript, at that spot, before a card is ever made.

The claim is the model's own writing, and it can drift.
Watch for three things:

- **Added precision.** The speaker said "soon" and the claim says "by 2027".
- **Added strength.** The speaker said "can" and the claim says "will".
- **Added content.** The claim includes a consequence the speaker never mentioned.

![A card whose claim says more than its quote, flagged by the model's suggestion](/images/tyromancers-reviewing/claim-drift.png)

Here the quote is six words: "I think that is incredibly optimistic."
The claim turns that into a firm forecast with an 18-month deadline, and the deadline was someone else's.
The suggestion says so: unsure, check the claim.

If the claim is nearly right, open "Edit", fix it, and then accept.
If it misreads the quote badly, reject it; "Claim misreads the quote" is on the list of reasons.
You don't need to fuss over the other fields, like dates and categories, unless something is plainly wrong.

One field is worth a glance: what settles it.
A prediction with a deadline ("within six months") is settled by a date.
One that ends when something happens ("she will be indicted") is settled by that event.
One with neither ("prices will keep rising") is kept, but it stays off the site until there is something to check it against.

## The model's suggestion

Most cards carry a suggestion from a second model: accept, reject or unsure, with a score and one sentence of reasoning.
Treat it like a note from a colleague who read quickly.
It is often right, it is sometimes wrong, and working out how often is the whole reason I'm asking you to do this.

Some cards deliberately show no suggestion.
Those are a control group, so that I can tell whether seeing the suggestion changes what people decide.
Don't go looking for it.

You may also get a card that looks plainer than the rest and asks for a second opinion.
Someone else has already decided that one, and you aren't shown what they chose.
If two careful people disagree about a card, that tells me the rules are unclear, which is worth knowing.

## What happens to your decisions

An accepted prediction, once I've also confirmed who the speaker is, appears on that person's public page.
For now each one is shown as "not yet checked", because nothing resolves them yet.

Your decisions are also the yardstick.
Once there are a few hundred, I can measure how often the model agrees with a human, and decide how much of this it can be trusted to do alone.
The goal is not for people to review everything for ever.
It is to find out, with numbers, where the machine needs us.

## A few cards to try

Cover the answers and have a go.

1. *"There is no way they hold the House."* (Said before a midterm election.)
2. *"I worry about what this does to kids."*
3. *"They might do a bit better than people expect."*
4. *"That is never going to happen."* (About a tax policy the hosts had just been discussing.)
5. *"Elon says Mars by 2030."*
6. *"Which is one more reason they'll probably raise prices again at some point."* (An aside, in the middle of a story about something else.)
7. *"I expect both of them to be indicted, and I think very soon."* (A cabinet secretary, in a clip the hosts play from a hearing.)

Answers:

1. Accept. It is confident, it is about a particular coming event, and election night settles it.
2. Reject: a fear. It says nothing about what will happen.
3. Reject: a bare possibility. "Might be" allows it without calling it.
4. Accept, with care. The quote alone says nothing, so the claim has to spell out what will never happen, and you should check the turns around it to see that it got that right.
5. Reject: someone else's prediction, unless the speaker goes on to agree.
6. Shelve. It leans, and you could check it, so it is a prediction. Nobody will ever look it up.
7. Accept. It's a clip, so the prediction belongs to the secretary, not to the hosts who played it.

The full rules are longer than this, and they're behind the `?` on every card if you want to look something up.
You won't need most of them.
When a card makes you stop and think for more than half a minute, that is information too: press Skip, and tell me about it afterwards.
