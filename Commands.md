# Commands

**You don't need commands to play.** Anything you type without a `/` is what your character says or does, and the
GM takes it from there: "I sneak up and shoot the goblin", "I ask the innkeeper about the missing girl", "I drink
my potion and back away". The GM uses the same rules and dice as the commands.

Commands run on your computer: they're instant, free, and work even when the GM is offline. In the game, `/help`
(or F1) shows the everyday ones and `/help combat` the fight shortcuts.

## Keys

| Key | What it does |
|---|---|
| Ctrl+R | Roll the check the GM asked for |
| F2 | End your turn in a fight |
| F1 | Help |
| Ctrl+S | Save (the game also saves by itself) |
| Ctrl+Q | Quit (your game is saved) |
| Ctrl+P | The command palette |

## Everyday commands

| Command | What it does |
|---|---|
| `/roll` | Roll the check the GM asked for. `/roll 2d6+3` rolls any dice; add `adv` or `dis` for a d20 with advantage or disadvantage |
| `/end` | End your turn in a fight |
| `/rules advantage` | Explain a rule, condition or weapon mastery. `/rules` on its own lists every topic |
| `/spells` | Your spells and spell slots |
| `/people` | How the people you've met feel about you (Friendly, Indifferent or Hostile), and why |
| `/learn` | Pick the spells you're owed after levelling up |
| `/swap cure wounds for entangle` | Cleric or ranger: change a prepared spell after a long rest |
| `/copy spell scroll (fireball)` | Wizard: copy a scroll into your spellbook (2 hours and 50 GP per spell level) |
| `/inspiration` | Spend Heroic Inspiration by itself on your next failed roll |
| `/newgame` | Start a new hero (your current game stays saved) |
| `/load` | Switch between saved games |
| `/settings` | Where the settings file is, and what each setting is now |
| `/apikey` | Add or replace the key for your GM. `/apikey claude` or `/apikey gemini` picks which; `/apikey forget` removes it |
| `/signout` | Sign the game out of ChatGPT: it cancels the login at OpenAI and forgets it here |
| `/switchgm` | Change the GM: Claude, Gemini, ChatGPT or a local model (also to set up or change a local model, see [Local Models](Local-Models)). The story carries on with the new one |
| `/help`, `/help combat` | The command lists |

## Combat shortcuts

Optional: they do the same as telling the GM, straight away, and cost no GM request until you end your turn.

| Command | What it does |
|---|---|
| `/attack goblin` | Attack. `/attack goblin with shortsword` picks the weapon; `/attack goblin offhand` makes the Light extra attack |
| `/shove goblin`, `/grapple goblin`, `/punch goblin` | Unarmed strikes |
| `/cast fire bolt at goblin` | Cast a spell. Add `level 2` to cast it with a higher slot |
| `/move goblin`, `/move away` | Step up to an enemy, or back off out of reach |
| `/dash`, `/disengage`, `/dodge`, `/hide`, `/stand`, `/escape` | The other things you can do on your turn |
| `/use potion`, `/throw acid at goblin` | Use or throw an item |
| `/equip longsword`, `/unequip shield` | Change what you're holding or wearing |
| `/feature second wind` | A class or species power. `/feature` on its own lists yours |
| `/rest short 2`, `/rest long` | Rest, spending 2 hit dice on a short rest (the GM says if it's safe) |
| `/check stealth`, `/save dex` | Roll a check or save you weren't asked for. Add `adv`, `dis` or `dc 15` |

## Short forms

| Short | Same as |
|---|---|
| `/r` | `/roll` |
| `/a` | `/attack` |
| `/c` | `/cast` |
| `/e` | `/end` |
| `/m`, `/approach` | `/move` |
| `/back` | `/move away` |
| `/f` | `/feature` |
| `/drink`, `/read` | `/use` |
| `/remove`, `/takeoff` | `/unequip` |
| `/breakfree` | `/escape` |
| `/inspire` | `/inspiration` |
| `/prepare` | `/swap` |
| `/h`, `/?` | `/help` |
| `/rule` | `/rules` |
