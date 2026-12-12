# Choosing your GM

The GM (Game Master) is the AI that tells the story, plays everyone you meet and decides what happens. The game
itself does every roll and sum, so whichever GM you pick, the rules and dice work the same.

The first time you start the game, it asks **"Which GM do you want to use?"**: Claude, Gemini, ChatGPT,
OpenRouter or a local model.

| | Claude | Gemini | ChatGPT | OpenRouter | Local model |
|---|---|---|---|---|---|
| Made by | Anthropic | Google | OpenAI | Many (DeepSeek, Claude, GPT, Gemini, …) | Various (Qwen, Llama, …) |
| What you need | A Claude plan with the Claude CLI, or a Claude API key | A Gemini API key | A ChatGPT Go, Plus, Pro or Business plan | An OpenRouter API key | A model running on your computer, or another one at home |
| Free option | No (but Max, Ultra and Team plans include API credit) | Yes, with tight daily limits | No (ChatGPT Free can't be used) | Yes, some models, with daily limits | Yes, always |
| Storytelling | The strongest | Good; the smaller models are simpler | Good, and keeps to the rules | Depends on the model you pick | Depends on the model; slow on ordinary computers |

You can change your mind later: see [Switching GM](#switching-gm).

## Claude

There are two ways to connect Claude. If both are there, a new story uses the API key.

### With your Claude CLI login (no key needed)

If you have a Claude plan (Pro, Max, Ultra, Team), the game can use your Claude CLI login. Turns count against
your plan's usage limits, the same as using the Claude CLI yourself.

1. Install the `claude` command-line tool:
   - Linux and Mac: `curl -fsSL https://claude.ai/install.sh | bash`
   - Mac with Homebrew: `brew install --cask claude-code`
   - Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`
2. Open a **new** terminal window, type `claude`, and log in. Then type `/exit`.
3. Start the game (type `quill`, or double-click the download). The top bar says **GM: Claude CLI**.

**The Claude desktop app on its own isn't enough.** It keeps its own copy of the Claude CLI and its login to itself,
so the game can't use it. Install the `claude` command as above, even if you already have the app.

The GM is sandboxed: it can't use the Claude CLI's files, shell or web tools, and none of your Claude CLI settings,
hooks or MCP servers are loaded. It only gets the game's own actions.

### With a Claude API key

An API key is paid per use, from your Claude API account (the Claude Console).

1. Go to https://platform.claude.com, sign in, add credit, and make an API key (it starts with `sk-ant-`).
2. Start the game. If the Claude CLI isn't set up, it asks for the key: paste it in. Otherwise type `/apikey claude`.
3. The top bar shows the model (e.g. **GM: Opus 5.5**) and a running estimate of what you've spent.

The key is kept in its own private file next to your settings (`api-key`), readable only by your account, and only
this game uses it. It's never shown in full, saved in your game or sent to the GM. `/apikey forget` removes it.
(If you set the `ANTHROPIC_API_KEY` environment variable, that works too and wins over a saved key.)

**On Claude Max, Ultra or Team?** Your plan includes monthly API credit: $100 on Max, $200 on Ultra, and on Team
$20 to $100 a seat (up to $500 pooled). So you can play with a key at no extra cost:

1. In your Claude billing settings, link a Claude Console account and claim the credit.
2. Make an API key in the Console, and paste it into the game.

The credit renews each month and doesn't roll over. Free and Pro plans don't include it. Details:
https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers

## Gemini
Note: Google doesn't want third-party apps offering a way to sign in to Gemini with your Google account, so an API key is the only option.

Gemini uses an API key from Google AI Studio.

1. Go to https://aistudio.google.com, sign in with a Google account, and make an API key.
2. Start the game and pick Gemini (or type `/apikey gemini`), and paste the key in.
3. The game checks the key with Google, and tells you if it's a free one.

The key is kept in its own private file (`gemini-key`), like the Claude key. The game only ever uses the key you
give it: a `GEMINI_API_KEY` set on your computer for other programs is ignored.

### Free or paid?

**A paid key is recommended.** A free key works, but:

- Google's free tier allows only about **20 GM requests a day for each model**, and a turn often takes 2 or 3
  (one more for each roll or game action). That's roughly 8 to 10 turns a day per model. The limit resets at
  midnight Pacific time.
- Only **5 requests a minute**. On a free key the game spaces its requests out by itself (you'll see "The GM is
  thinking" a little longer when you play fast).
- Google may use what you send on the free tier to improve its products. Paid keys aren't used that way.

To make your key a paid one, turn on billing for its project in Google AI Studio.

### The model ladder

The game starts with the best Gemini model your key can use, and moves down a step when a model is busy or its
daily limit is used up:

Gemini 4 Hydrogen → 3.8 Flash → 3.6 Flash → 3 Flash (preview) → 3.5 Flash-Lite → 3.1 Flash-Lite

Each step down is a smaller model, so the storytelling may get simpler as the day goes on. The game tells you when
it moves down, and the top bar shows the model in use. Each model has its own free daily limit, so moving down also
means a free key keeps playing longer.

To start lower (cheaper on a paid key), set `model = "gemini-3.8-flash"` in the [Settings](Settings).

## ChatGPT

Sign in with your ChatGPT account, and your plan pays for the GM: no API key needed. It needs a **Go, Plus, Pro
or Business** plan; ChatGPT Free can't be used. **For players 18 and over:** OpenAI's rules don't allow violent
content for anyone younger, and adventures have fights.

1. Start the game and pick **ChatGPT** (if you've played before, type `/switchgm` and pick it), then
   **Continue with ChatGPT**.
2. Your browser opens ChatGPT. Sign in, and allow Quill & Dice to use your ChatGPT plan. (On ChatGPT Free, it
   says "A required permission is unavailable" and you can't continue.)
3. Back in the game, a note says you're using your ChatGPT plan. The top bar shows the model, e.g. **GM:
   GPT-6.2-Sol · your ChatGPT plan**.

- **Turns count toward your plan's usage limits**, like using ChatGPT itself. You can see your usage, and set a
  limit for Quill & Dice, at https://chatgpt.com/settings/usage.
- **The login stays on your computer**, in its own private file next to your settings (`chatgpt-login`), readable
  only by your account. The game never sees your password. The login renews itself while you play; you only
  sign in again if you haven't played for 30 days.
- **`/signout`** signs the game out: it cancels the login at OpenAI and forgets it here.
- **The model:** the game uses the first model OpenAI lists for your plan. To pick another, set its name in the
  [Settings](Settings), e.g. `model = "gpt-6.2-astra"` (a `gpt-` name only applies to ChatGPT).
- **An OpenAI API key** (from platform.openai.com) isn't supported yet. A key isn't a ChatGPT login: it pays from
  its own prepaid credit, not your plan. OpenAI's models can be used through [OpenRouter](#openrouter) instead.

OpenAI's own page explains which plans work, the limits and the settings:
https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites. Quill & Dice is
not made or endorsed by OpenAI.

## OpenRouter

One OpenRouter key lets the GM use hundreds of AI models from many companies (DeepSeek, Claude, GPT, Gemini and
more), paid as you go from credit you add. Nothing runs on your computer: the models run on their servers.

1. Go to https://openrouter.ai, make an account, and add some credit (a few dollars goes a long way: see
   [Costs and limits](Costs-and-limits)).
2. Make an API key on OpenRouter's Keys page (it starts with `sk-or-`). **Give it a spending limit** when you
   make it, say $5: then it can never spend more than that, whatever happens.
3. Start the game and pick **OpenRouter** (if you've played before, type `/switchgm` and pick it), and paste the
   key in. The game checks it with OpenRouter.
4. Pick a model. Each one shows a rough guess of what a turn costs:

   | Model | |
   |---|---|
   | Nemotron 3.5 Super (free) | Free, slower, with a daily limit |
   | DeepSeek V4 Flash (the default) | Cheap, and good with the game's rules |
   | DeepSeek V4 Pro | A better storyteller, still cheap |
   | Claude Sonnet 5.5 | The strongest here, and dearer |

   Or choose **Type another model** and give any name from OpenRouter's Models page, like
   `deepseek/deepseek-v4-flash`. The game checks that it can use tools (the game's actions), which the GM needs.

The top bar shows the model and what you've spent, e.g. **GM: deepseek/deepseek-v4-flash (OpenRouter) ·
$0.01**. The spending comes from OpenRouter itself, so it's exact.

- **The key** is kept in its own private file next to your settings (`openrouter-key`), readable only by your
  account, and the game only ever sends it to OpenRouter. `/apikey openrouter` replaces it;
  `/apikey openrouter forget` removes it.
- **Free models** need no credit, but they only allow a few turns a day, are often busy (the game then says to
  wait or pick another model), and the companies running them may keep what you send.
- **Cheaper models are weaker GMs.** In testing, DeepSeek V4 Flash played well, but now and then it described
  treasure without actually handing it over, so it never reached your inventory. The game's rules still hold:
  a weaker model makes a poorer story, never wrong dice or free gold.
- **Effort:** the game asks for `low` effort, whatever your OpenRouter account's default is. Change it with
  `effort` in the [Settings](Settings).
- To change model later, pick OpenRouter again in `/switchgm`, or set `openrouter_model` in the
  [Settings](Settings).

## Local models

Play with a model running on your own computer, or another one at home. It's free and private.

1. If you don't have one yet, install a model that fits your computer or server, the way you prefer: Ollama, LM
   Studio or llama.cpp. With Ollama, for example: `ollama pull qwen3:8b`.
2. Set these environment variables on the computer running it, then restart the program (Ollama shown):
   - `OLLAMA_CONTEXT_LENGTH=16384` gives the model enough memory for the GM's instructions and your story.
   - `OLLAMA_HOST=0.0.0.0`, only if the model runs on another computer: it lets your network reach it (also allow
     port 11434 through that computer's firewall, and keep it on your home network).
3. Start the game: the first time, pick **A local model** when it asks which GM you want; if you've played
   before, type `/switchgm` in the game and pick **A local model**.
   Give it the address (`http://localhost:11434/v1`, or the other computer's, like `http://192.168.1.50:11434/v1`)
   and the model's name (like `qwen3:8b`).

[Local Models](Local-Models) explains what to expect: speed, your GPU, and models trained for D&D.

## Switching GM

- **Change your GM** in the game with `/switchgm`: it asks the same question as the first start. For Claude it
  uses your API key if you have one, otherwise your Claude CLI login. You can also set `backend` in the
  [Settings](Settings): `"gemini"`, `"chatgpt"`, `"openrouter"`, `"local"`, or for Claude `"cli"` (Claude CLI) or
  `"api"` (a key).
- **A story keeps the GM it was started with**, which remembers it. If that GM stops working (say you log out of
  Claude CLI, or sign out of ChatGPT) or you switch, the story moves to the new GM, which gets a recap of the
  story so far and picks up where you left off. The game tells you when this happens.
- **Your keys:** type `/apikey` to add or replace the key for the GM you're using (`/apikey claude`,
  `/apikey gemini` or `/apikey openrouter` to pick), or `/apikey forget` to remove it.
- **No GM at all?** The game still runs, with the GM offline, and tells you why and what to do. Commands like
  `/roll`, `/check` and `/rules` work without it.
