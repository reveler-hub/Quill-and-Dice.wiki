# Local Models

You can play with a model running on your own computer, or on another computer at home, instead of Claude or
Gemini. It's free and private: your story never leaves your network. The setup steps are in the
[README](https://github.com/reveler-hub/Quill-and-Dice#choose-your-gm); this page explains what to expect.

## Smaller models work, but take longer

The game does every roll and sum itself, so even a small model can be the GM: it only has to tell the story and
ask the game to do things. A weak model makes a poorer story (it may forget a rule, or suggest something your
character can't do), but it can never fudge the dice or hand out free gold, because the game checks every action.

What a small model costs you is **time**. A GM turn is often several requests (one for each roll or action), and on
an ordinary computer each one can take a minute or more.

## Is the model using your GPU?

The best check is: **is this model using all, or nearly all, of my GPU?** With Ollama, run `ollama ps` while the
model is loaded, and look at the PROCESSOR column.

- **Yes** (`100% GPU`): replies are much faster, and you might be able to use a slightly bigger model, which
  tells a better story.
- **No**, the work is split between the GPU and the CPU (like `40%/60% CPU/GPU`): replies are slow, at least
  5 minutes. Try a smaller model.

The memory window counts too: the game needs about 16,000 tokens (`OLLAMA_CONTEXT_LENGTH=16384`), and that memory
sits on the GPU next to the model.

For example, Qwen3 8B on an RTX 2060 (6 GB) is split across the GPU and the CPU: in testing, each request took
1 to 3 minutes, and one turn in a fight (standing up, Action Surge, then an attack) took about 12 minutes. Qwen3 4B
fits on that card entirely, so it's faster.

Played with a local model? Please tell us how it went, and on what computer, in
[this issue](https://github.com/reveler-hub/Quill-and-Dice/issues/1).

## If the model seems to ignore the rules

- **A yellow note says it "sees only part of the GM's instructions":** its memory window is too small, so the start
  of the instructions is cut off. For Ollama, set `OLLAMA_CONTEXT_LENGTH=16384` on the computer running it and
  restart Ollama.
- **It skips a step, like standing up before attacking:** the game refuses what isn't allowed and tells the GM how
  to put it right, and most models then correct themselves. Telling it one step per sentence also helps.
- **"This model can't use the game's actions":** the model doesn't support tools, which the GM needs. Pick one that
  does, like Qwen3.

## Custom D&D models

Models trained for D&D or roleplay (Wayfarer, Mistral Nemo roleplay models and the like) haven't been tested: the
hardware for it wasn't available. They may not work well if they have their own game tools or dice rules built in,
because the game expects the GM to use only its actions.

If you can run one and are willing to test it, please tell us how it went in
[this issue](https://github.com/reveler-hub/Quill-and-Dice/issues/2). If such a model tries to use
its own tools, a rule could be added to the GM's instructions telling it to use only the game's.
