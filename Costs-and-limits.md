# Costs and limits

## How the game keeps turns cheap

The GM is only asked for what needs imagination. Everything else happens on your computer, for free:

- **The game does every rule and number**, so the GM's messages are short: it asks the game for a roll or a fight
  instead of working them out.
- **Caching.** Each turn re-sends the GM's instructions and the story so far, but the AI provider keeps a copy of
  what it saw last time and charges much less for it: about 5% of the normal price on Claude, and 5 to 10% on
  Gemini (where it's "best effort": usually about half of each request). A local model has no bill, so there's
  nothing to save, but Ollama, LM Studio and llama.cpp keep a copy too while the model stays loaded, so each turn
  they only read what's new, and reply sooner.
- **Only what changed.** Your character sheet is sent once and again only when it changes (a level-up, new gear).
- **One message per round of a fight.** Attacks and spells made with commands are held until you end your turn
  (`/end` or F2), and the whole round, every enemy's turn included, goes to the GM in one message.
- **Recaps.** A long story is folded into a short "story so far" written by a cheaper model (see
  [How the GM works](How-the-GM-works#remembering-a-long-story)).
- **Low effort.** Narration doesn't need deep reasoning, so the GM runs at `low` effort unless you change it.

## Roughly what a turn costs

The top bar shows a running estimate when you play with an API key. Prices are the providers' own (December 2026)
and change from time to time.

| GM | About per turn | Notes |
|---|---|---|
| Claude Opus 5.5 (API key, the default) | 2 cents | $4 / $20 per million tokens in / out |
| Claude Sonnet 5.5 (API key) | 1 cent | `model = "claude-sonnet-5-5"` |
| Claude CLI login | Nothing extra | Counts against your plan's usage limits |
| Gemini 4 Hydrogen (paid key) | 2 cents | The top of the Gemini ladder |
| Gemini 3.8 Flash (paid key) | 1 cent | Google's Flash prices double on 1 January 2027 |
| Gemini Flash-Lite (paid key) | Under half a cent | |
| Gemini (free key) | Nothing | About 20 requests a day per model |
| ChatGPT plan | Nothing extra | Counts against your plan's usage limits (Go, Plus, Pro or Business) |
| OpenRouter, DeepSeek V4 Flash | Under a tenth of a cent | In a live test, 14 turns with a fight and rolls cost under 1 cent |
| OpenRouter, Claude Sonnet 5.5 | Several cents | The game's guess is about 7 cents before caching |
| OpenRouter, free models | Nothing | A few turns a day, and often busy |
| A local model | Nothing | Runs on your own computer, but *might be* slower (see [Local Models](Local-Models)) |

A turn with a dice roll or a game action takes an extra request or two, so it costs a little more than one with
only talking. In a live test, 13 turns on Claude Opus with 3 recaps cost about $0.29.

## When it runs out

The game never loses your story: the game is saved, and the popup offers **Retry** (send it again) and **Ok**
(your words go back in the box, so nothing has to be typed again). Commands like `/roll` and `/rules` keep
working.

### Claude CLI login

Your plan's usage limit is reached: the popup says **"Usage limit reached"** and, when the Claude CLI says, the time
it comes back. Choose Retry once it's back.

### Claude API key

- **Out of credit**: add credit in your Claude API account, then Retry.
- **Monthly spending cap reached**: the GM can't answer until the cap resets (or you raise it).
- **Too many requests**: wait a minute, then Retry.
- **Max, Ultra or Team credit used up**: it renews next month (it doesn't roll over).

### ChatGPT plan

- **ChatGPT usage limit reached**: your plan's usage (or a limit you set for the game) is used up for now. The
  popup links to https://chatgpt.com/settings/usage, which shows when it comes back; then Retry.
- **ChatGPT is busy**: wait a minute, then Retry.

### OpenRouter key

- **Out of credit**: add credit on OpenRouter's Credits page, or pick a free model with `/switchgm`, then Retry.
- **The key's spending limit is reached**: the key turns down requests until you raise its limit on OpenRouter's
  Keys page.
- **OpenRouter says to wait**: too many turns in a short time, a free model's daily limit, or the company running
  the model is busy. Wait a little and Retry, or pick another model with `/switchgm`.

### Gemini key

- **A model's free daily limit is used up**: the game moves down to the next model by itself and tells you.
- **Every model's limit is used up**: the popup says so; the limits reset at midnight Pacific time.
- **Too fast** (free key): the game waits and tries again by itself; you only see a popup if that fails twice.
- **Busy**: the game moves down to the next model. If every model is busy, wait a minute and Retry.

## Ways to make your usage last longer

- Pick a cheaper model in the [Settings](Settings): `"claude-sonnet-5-5"` or `"gemini-3.8-flash"`, or a cheap
  OpenRouter model like DeepSeek V4 Flash.
- Keep `effort` at `"low"`.
- Use the free shortcuts in fights (`/attack`, `/cast`, then `/end`): they cost no GM request until the round
  ends. See [Commands](Commands#combat-shortcuts).
- Long pauses between turns are fine for your game, but the provider's cache may expire (after 5 minutes on
  Claude), so the first turn after a break costs more: the whole story is read again at the full price.

### The hour-long cache (`long_cache`)

With a Claude API key, you can choose to have Claude keep its cache for **an hour** instead of 5 minutes: set
`long_cache = true` in the [Settings](Settings). It's off by default, because it isn't free:

- **Each time the cache is written, it costs 2× the normal input price** instead of 1.25×. Reading from it costs
  the same either way, and every turn that reads it keeps it alive for another hour.
- **It pays off if you often pause between 5 minutes and an hour** (making tea, reading the rules, thinking about
  your next move), because the turn after the pause reads the story from cache instead of paying full price.
- **It doesn't help** if you play in quick turns (the 5-minute cache already stays warm) or take breaks longer
  than an hour (both caches have expired).

It only applies to a Claude API key: the Claude CLI manages its own caching, and Gemini's cache is automatic. The cost
readout in the top bar includes the higher write price.
