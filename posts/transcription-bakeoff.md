---
title: Who Said That?
date: 2026-12-15
slug: transcription-bakeoff
description: |
  I ran 23 hours of podcasts through three commercial transcription APIs and four combinations of open models. Getting the words right is nearly solved; getting the speaker right is not.
image: /images/transcription-bakeoff/header.png
draft: true
---

I'm working on a side project that keeps score on public figures.
People go on podcasts and make confident predictions about elections, wars, and AI, and then nobody checks.
I'd like to check.

The first step is turning hours of audio into text, and for this project a transcript has to get two things right.
It needs the words, but it also needs to know *who said them*.
A typo in a transcript is annoying.
A transcript which puts Destiny's prediction into Ben Shapiro's mouth is worse than no transcript at all.

There are several companies that will do this for about 20 cents per hour of audio, and there are open models that you can run yourself.
I wanted a comparison on the kind of audio I care about -- long conversations, several people, lots of interrupting -- so I ran one.

## The setup

Some podcasts publish their own transcripts, with the speakers named, which makes for handy ground truth.
I picked 13 episodes, about 23 hours in total: six from Lex Fridman, five from Conversations with Tyler, and two from Huberman Lab.
They range from one person talking for an hour to a five-hour, five-person debate about Israel and Palestine.

The commercial contenders were AssemblyAI (two different models), ElevenLabs, and Deepgram.
I left out Google's Gemini Transcribe because it only labels speakers on recordings up to 15 minutes, and my shortest episodes are about an hour.

On the open side, you need to assemble the system yourself out of two parts.
One model writes down the words, and another, called a diarizer, works out who was talking when.
Then you line up the two outputs by time.
I tried two of each:

* For words: NVIDIA's [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), and [WhisperX](https://github.com/m-bain/whisperX), which wraps OpenAI's Whisper large-v3
* For speakers: NVIDIA's [Nemotron 3 Diarization](https://huggingface.co/nvidia/Nemotron-3-Diarization), and [pyannote community-1](https://huggingface.co/pyannote/speaker-diarization-community-1)

That makes four combinations, which I ran on a rented NVIDIA L4 -- a small, cheap data center GPU -- using Google Cloud Run.
None of the systems were told how many speakers to expect.

## The results

![Two bar charts covering eight systems. Words given to the wrong speaker range from 1.2% for AssemblyAI STT 3.7 to 8.5% for Deepgram Nova-3, with Parakeet plus Nemotron at 2.0%. Words missed or misheard range from 2.2% for ElevenLabs to 4.0% for Parakeet.](/images/transcription-bakeoff/overall.png)

On words, everybody is pretty good.
The best and the worst are less than two percentage points apart, and for every system, 40 to 50% of the mistakes are in that one five-hour debate.
ElevenLabs is the clear winner here.

On speakers, the spread is much wider: the worst system makes seven times as many mistakes as the best one.
AssemblyAI's newer model wins.

The thing that surprised me is third place.
Parakeet plus Nemotron, two open models glued together, lands just behind AssemblyAI's cheaper model on both charts.
It also costs about a quarter as much to run:

<table class="table">
<thead>
<tr><th>System</th><th>Missed or misheard</th><th>Wrong speaker</th><th>Wrong speaker, median episode</th><th>Cost per hour of audio</th></tr>
</thead>
<tbody>
<tr><td>AssemblyAI STT 3.7</td><td>2.9%</td><td>1.2%</td><td>0.2%</td><td>$0.23</td></tr>
<tr><td>AssemblyAI Universal-2</td><td>3.8%</td><td>1.6%</td><td>0.4%</td><td>$0.17</td></tr>
<tr><td>Parakeet + Nemotron</td><td>4.0%</td><td>2.0%</td><td>0.6%</td><td>$0.04</td></tr>
<tr><td>WhisperX + Nemotron</td><td>3.9%</td><td>2.4%</td><td>0.7%</td><td>$0.07</td></tr>
<tr><td>Parakeet + pyannote</td><td>4.0%</td><td>3.2%</td><td>1.3%</td><td>$0.07</td></tr>
<tr><td>ElevenLabs Scribe v3</td><td>2.2%</td><td>3.3%</td><td>0.3%</td><td>$0.20</td></tr>
<tr><td>WhisperX + pyannote</td><td>3.9%</td><td>3.5%</td><td>1.5%</td><td>$0.09</td></tr>
<tr><td>Deepgram Nova-3</td><td>3.9%</td><td>8.5%</td><td>3.2%</td><td>$0.26</td></tr>
</tbody>
</table>

But look at ElevenLabs.
Its overall score for speakers is mediocre, and yet on the median episode it's nearly the best.
What's going on there?

## Averages lie

![A grid of eleven episodes by eight systems, shaded by the share of words given to the wrong speaker. Most cells are under 4%. The dark cells are Deepgram on three episodes, ElevenLabs on the Cursor team episode at 14.4%, and most systems on the Israel-Palestine debate.](/images/transcription-bakeoff/by-episode.png)

ElevenLabs does great on almost everything, and then falls on its face in the episode with the Cursor team.
That episode is Lex plus four co-founders of similar age, all talking about the same thing.
I ran it four times, and got the same failure each time.

![Two timelines of the Cursor team episode, with one lane per speaker. In the ElevenLabs timeline, many of the turns by Michael, Arvid and Sualeh are marked as credited to someone else. In the Parakeet plus Nemotron timeline almost none are.](/images/transcription-bakeoff/cursor-team.png)

What bothers me about this failure is how quiet it is.
ElevenLabs correctly reported that there were five people in the room.
The words are excellent, and the transcript reads perfectly well.
It's just that, depending on the run, between 35% and 41% of what Michael said isn't credited to him.
If I hadn't had the published transcript to compare against, I would never have noticed.

Meanwhile, all four of the open combinations handled this episode just fine.

Deepgram's problem is a different one: it miscounts the people.
In Tyler's interview with Mark Koyama and Noel Johnson, it decided there were only two speakers and merged two of them into one, which is how you get 43% of the words on the wrong person.

Finally, notice the Russia-Ukraine row, where every system gets at least 3.4% wrong.
When eight systems all make the same mistake, I start to wonder about the answer key.
There are 14 turns in that transcript where all eight disagree with the published speaker, and all eight agree with each other.
I haven't gone back to listen yet, but I know where I'd put my money.

## Running it yourself

Parakeet and Nemotron are *fast*.
On the five-hour debate, the two of them together needed about two and a half minutes of actual inference.
In fact, the GPU spent more time starting up and loading models than it did transcribing.
That's why the price depends on how you run it: my 4 cents is an average that's helped along by the long episodes, and a typical one-hour podcast cost closer to 6 cents.
If you batched up many episodes per GPU, it would be cheaper still.

The choice of diarizer mattered more than the choice of transcriber.
Swapping pyannote for Nemotron cut speaker mistakes by about a third, and it ran several times faster.

WhisperX had one bad habit, which was skipping speech.
It left out about 900 words in long stretches, compared to 100 for Parakeet.
At one point in the debate, it also got stuck and wrote "do you believe that" fourteen times in a row.
I think this has to do with how WhisperX batches its work rather than with Whisper itself, but I didn't test plain Whisper to find out.

## How much to trust this

Some caveats, if you're planning to make a decision based on these numbers:

* This is 13 episodes, all in English, all professionally recorded. Your noisy Zoom call is a different problem.
* I ran AssemblyAI's STT 3.7 and ElevenLabs three times each (plus that fourth try on Cursor), and everything else once. The repeat runs of AssemblyAI were nearly identical; ElevenLabs moved around by about a percentage point on the two debates.
* "Missed or misheard" doesn't count *extra* words. Published transcripts are cleaned up, so a system that faithfully writes down every "you know" would be punished for being accurate. ElevenLabs keeps the most of these; I had AssemblyAI and Deepgram set to drop filler words.
* "Wrong speaker" is a share of the words each system wrote down, so a system that skips the hard parts gets off a little easy. If I only give credit for a correct word on the correct person, AssemblyAI's STT 3.7 is still first (4.0% wrong), but ElevenLabs and Universal-2 (both 5.2%) come out ahead of Parakeet plus Nemotron (5.8%).
* My ground truth is whatever the publisher says it is, mistakes and all.

## So which one?

For my project, I'm going with AssemblyAI.
I have about 940 hours of back catalog to start with, which would cost around $215, versus $41 if I ran Parakeet and Nemotron myself.
Crediting a prediction to the wrong person is the most embarrassing mistake my site could make, and $175 is a fair price for making it less often -- and for not having to babysit a GPU.

But if I had 10,000 hours instead, or audio that I didn't want to send to anybody, I'd run the open models and feel fine about it.

The bigger lesson is the one from the Cursor episode.
If I'd picked a system by reading vendor benchmarks, or by trying it on an episode or two and skimming the output, I could easily have picked one that fails silently on precisely the thing I care about.
The whole experiment cost about $50 -- and that's counting the repeat runs.
Go find some data that looks like yours, and check.
