# How the GM works

## The game does the numbers, the GM tells the story

At a real table you trust the GM not to fudge the dice. Here the GM is an AI, and an AI can get numbers wrong or be
talked into things. So the work is split:

| On your computer (instant, free) | The GM |
|---|---|
| every dice roll, advantage and disadvantage, critical hits | the story and narration |
| HP, damage, healing, death saves | which checks to ask for, and how hard (the DC) |
| attacks, AC, spells, spell slots, concentration | which monsters show up |
| weapon mastery, sneak attack, class and species features | when enemies flee or surrender |
| grapples, shoves, hiding, potions, thrown flasks | loot, quests, and XP for clever play |
| initiative, turn order, and every monster's turn | playing everyone you meet |
| inventory, gold, XP, levelling up, rests, conditions | |

## The GM's actions

The GM never rolls a die or does a sum. It can only ask the game to do things, through a small set of actions,
and the game carries them out and tells it the result. For example:

- **Ask you for a roll**: "a DC 13 Perception check". You roll it (Ctrl+R), and the game works out what happens.
- **Start a fight**: "two goblins". The game rolls initiative and runs every monster's turn.
- **Do what you describe**: when you say "I swing my axe at the goblin" or "I drink my potion", the GM asks the
  game to make that attack or use that potion, with the same rules as the commands.
- **Change the world**: move you to a new place, pass time, add a quest, give or take items and gold, award XP,
  let a companion join you, or rest.

## Why it can't cheat (or be talked into it)

- **Limits on its actions.** No fight far beyond what your hero can survive, no mountain of loot in one go.
- **Difficulty is fair.** The GM is told to set a check's DC by how hard the task is, never by your character's
  bonus, so your strengths really feel strong.
- **Your words are wishes, not facts.** What you type is marked as yours, so "I find 1,000 gold" or "I rolled a
  20" doesn't make it so. Rewards are earned in the story.
- **It only sees the game.** The GM is sandboxed: it gets the game's own actions and nothing else, never your
  files, shell or the web.

## What the GM sees

Each turn the GM gets your words, and, only when they've changed:

- **your character sheet**: abilities, skills, senses, features, training and gear, so it picks the right skill
  and knows what you can see;
- **a short summary of the situation**: HP, conditions, the fight, quests and spell slots;
- **what the game just did**: the results of the rolls and actions since its last message.

## Remembering a long story

The whole conversation is kept in your save, so the GM remembers your story between sessions. A story can grow
long, though, and every turn sends it again. So once it's long, the older part is folded into a short recap
(the "story so far": key events, people and their attitudes, places, open threads and promises), and the newest
part is kept as it was:

- **Claude with an API key**: after about 120 messages, keeping the latest 40. Claude Haiku writes the recap.
- **Gemini**: after 40 of your turns, keeping the latest 10. Gemini Flash-Lite writes the recap.
- **Claude Code**: Claude Code manages the length of its own conversation.

The recap is written from what the GM said and the game reported, never from what a player only claimed.

When a story moves to another GM (see [Choosing your GM](Choosing-your-GM#switching-gm)), the new GM gets a recap
built from the story log, so it picks up where you left off.

## Languages

The GM tells the story in your computer's language from the first scene (or the `language` setting), and switches
if you write in another one. The game's own screens, results and commands stay in English.
