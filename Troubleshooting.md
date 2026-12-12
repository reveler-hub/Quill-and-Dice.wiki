# Troubleshooting

## The terminal says `quill` isn't found

Right after installing, open a **new** terminal window. If it's still not found, run `uv tool update-shell` once,
then open a new window again.

For a git copy, activate its virtual environment first (`source .venv/bin/activate`), then type `quill`. On Windows,
start it with `.venv\Scripts\quill` from the game's folder instead: PowerShell blocks `activate` with "running
scripts is disabled on this system".

## The GM is offline

The game still runs without a GM, and the story window says why. The usual reasons:

| The note says | What to do |
|---|---|
| There's no API key, and the Claude CLI isn't installed | Install the `claude` command and log in, or add a key with `/apikey` (see [Choosing your GM](Choosing-your-GM)) |
| You're not logged in to the Claude CLI | Quit, run `claude` in a terminal and log in, then start the game again |
| The game is set to use Gemini, but there's no Gemini API key yet | `/apikey gemini` |
| The game is set to use an API key, but there isn't one yet | `/apikey claude` |
| The game is set to use ChatGPT, but you're not signed in | `/switchgm`, then **ChatGPT**, and sign in |
| You're signed in, but Quill & Dice wasn't allowed to use your ChatGPT plan | Sign in again with `/switchgm` and allow it to use your plan (it needs Go, Plus, Pro or Business) |
| The game is set to use OpenRouter, but there's no OpenRouter API key yet | `/apikey openrouter` |
| The game is set to use a local model, but it isn't set up yet | `/switchgm`, then **A local model** |
| The game was started without its virtual environment | (git copies) Quit and start it with the virtual environment's Python, as the note says |

**Only have the Claude desktop app?** It isn't enough on its own: install the `claude` command too (see
[Choosing your GM](Choosing-your-GM#with-your-claude-cli-login-no-key-needed)).

## A popup says the GM couldn't answer

Every popup says what happened and what to do, and offers:

- **Retry**: send the turn again (or let the GM carry on from where it stopped).
- **Ok**: close it. If the GM never got your message, your words go back in the box, so you can send them when
  you're ready.

Your game is saved either way, and nothing is lost.

| Popup | Meaning |
|---|---|
| Usage limit reached | Your Claude plan's usage is used up for now; it says when it comes back |
| Out of API credit / Monthly spending cap reached | Add credit, or wait for the cap to reset |
| API key not accepted / Gemini key not accepted | The key has a typo or was turned off: Ok, then `/apikey` to replace it |
| Free Gemini key: today's limit is used up | Every Gemini model's free daily limit is used up; it resets at midnight Pacific time |
| Your ChatGPT plan can't be used here | It needs Go, Plus, Pro or Business; ChatGPT Free can't be used |
| ChatGPT usage limit reached | Your plan's usage is used up for now; https://chatgpt.com/settings/usage says when it comes back |
| Signed out of ChatGPT | The login ran out or was cancelled: `/switchgm`, then **ChatGPT**, and sign in again |
| Free Gemini key: too fast | More than 5 requests in a minute; wait a minute, then Retry |
| Gemini / ChatGPT is busy, Claude is overloaded | The provider is very busy; wait a minute, then Retry |
| Model not found | The model in your settings doesn't exist (any more): pick another in the [Settings](Settings). For a local model, download it (for Ollama, `ollama pull` and its name) or pick another with `/switchgm` |
| The GM got stuck | The GM took too many steps on one turn; what it did has happened, and Retry lets it carry on |
| Couldn't reach Claude / Gemini / ChatGPT / OpenRouter | Check your internet connection, then Retry |
| Couldn't reach the local model | Check the program running it (e.g. Ollama) is on, then Retry. It also says this if one request took over 10 minutes: try a smaller model |
| This model can't use the game's actions | The model doesn't support tools, which the GM needs: pick one that does (for a local model, like Qwen3) with `/switchgm` |
| The local model ran into a problem | Often it ran out of memory: Retry, or pick a smaller model |
| OpenRouter didn't accept the key | The key was deleted or mistyped: make a new one on OpenRouter's Keys page and add it with `/apikey openrouter` |
| Out of OpenRouter credit | Add credit on OpenRouter's Credits page, or pick a free model with `/switchgm` |
| OpenRouter says to wait | Too many turns at once, a free model's daily limit, or the model is busy: wait and Retry, or pick another model |
| The model's service had a problem | The company running the model had a problem: Retry, or pick another model with `/switchgm` |
| The GM gave an empty answer | The model sent back nothing, twice (busy free models do this): Retry, or pick another model |

See [Costs and limits](Costs-and-limits#when-it-runs-out) for more on running out.

## A local model is slow, or ignores the rules

Small models are slow when they don't fit on your GPU, and may skip steps or forget the rules. A yellow note in the
story says if the model's memory window is too small. See [Local Models](Local-Models) for what to check.

## "This story was played through …, and carries on with … now"

Your story moved to another GM, because the one it was played on stopped working or you changed GM. The new GM got
a recap, so it picks up where you left off. Nothing is lost.

## The GM moved down to a smaller Gemini model

A Gemini model was busy or its free daily limit ran out, so the game moved to the next model down. It's normal on a
free key. See [the model ladder](Choosing-your-GM#the-model-ladder).

## Updating

When a new version is out, a popup offers **View changelog**, **Update now** and **Not now**. To update by hand:

- Installed with uv: `uv tool upgrade quill-and-dice`
- A git copy: `git pull`, then `pip install -r requirements.txt`

On Windows, if you update by hand, close the game first: Windows won't let a program be replaced while it's running. That's also why, on
Windows, **Update now** carries on in a new window: it waits for the game to close, runs the upgrade and starts the
game again there. If it can't finish, that window says what to run and waits for you to press Enter.

## Where are my saves and settings?

Type `/settings` in the game: it shows both folders. See [Settings](Settings#where-games-are-saved).
