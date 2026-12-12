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
| `/ideas` | Stuck? The GM suggests two or three things you could do now, shown under the story. Say one, change it, or do something else |
| `/spells` | Your spells and spell slots |
| `/inventory` | What you carry, with a short note on what each thing is for (a weapon's damage, armor's AC, what a potion heals), what's equipped, and your money |
| `/abilities` | Your six abilities (STR, DEX, CON, INT, WIS, CHA): each one's bonus and score, its saving throw, what it's for and which skills use it, and how a score turns into the bonus you add |
| `/skills` | Every skill with your bonus, which ones you're proficient in, and your passive scores |
| `/quests` | Your quests, each with a short diary of what has happened and what you've found, dated by day |
| `/features` | What each of your powers does (class features, species traits, feats, invocations, weapon masteries), with the uses left and the command that uses it |
| `/people` | How the people you've met feel about you (Friendly, Indifferent or Hostile), and why, with their pronouns, anyone you've betrayed, and anyone who has died |
| `/pronouns` | Your hero's pronouns. `/pronouns she/her`, `he/him`, `they/them`, or your own (`/pronouns xe/xem`) changes them |
| `/backstory` | Your hero's past, which the GM weaves into the story now and then. `/backstory` and a few sentences changes it; `/backstory clear` removes it |
| `/learn` | Pick the spells you're owed after levelling up |
| `/swap cure wounds for entangle` | Cleric or ranger: change a prepared spell after a long rest |
| `/copy spell scroll (fireball)` | Wizard: copy a scroll into your spellbook (2 hours and 50 GP per spell level) |
| `/inspiration` | Spend Heroic Inspiration by itself on your next failed roll |
| `/newgame` | Start a new hero (your current game stays saved) |
| `/load` | Switch between saved games |
| `/settings` | Where the settings file is, and what each setting is now |
| `/apikey` | Add or replace the key for your GM. `/apikey claude`, `/apikey gemini` or `/apikey openrouter` picks which; `/apikey forget` removes it |
| `/signout` | Sign the game out of ChatGPT: it cancels the login at OpenAI and forgets it here |
| `/switchgm` | Change the GM: Claude, Gemini, ChatGPT, OpenRouter or a local model (also to change the OpenRouter model, or set up a local model: see [Local Models](Local-Models)). The story carries on with the new one |
| `/help`, `/help combat` | The command lists |

## Combat shortcuts

Optional: they do the same as telling the GM, straight away, and cost no GM request until you end your turn.

| Command | What it does |
|---|---|
| `/attack goblin` | Attack. `/attack goblin with shortsword` picks the weapon; `/attack goblin offhand` makes the Light extra attack |
| `/shove goblin`, `/grapple goblin`, `/punch goblin` | Unarmed strikes |
| `/spare` | Fight to knock foes out instead of killing them: a melee hit that drops one leaves them out cold (`/spare off` to stop) |
| `/cast fire bolt at goblin` | Cast a spell. Add `level 2` to cast it with a higher slot |
| `/move goblin`, `/move away` | Step up to an enemy, or back off out of reach |
| `/dash`, `/disengage`, `/dodge`, `/hide`, `/stand`, `/escape` | The other things you can do on your turn |
| `/use potion`, `/throw acid at goblin` | Use or throw an item |
| `/equip longsword`, `/unequip shield` | Change what you're holding or wearing |
| `/features second wind` | A class or species power. `/features` on its own explains them all |
| `/rage` | Barbarian: Rage (a bonus action). Extra damage, half damage from weapons, lasts while you keep attacking |
| `/reckless` | Barbarian: Reckless Attack, before your first attack. Advantage on your attacks, but on attacks against you too |
| `/smite`, `/smite 2` | Paladin: Divine Smite on your next hit (with a level 2 slot). Without it, the game asks when a melee attack hits |
| `/font slot 1`, `/font make 1` | Sorcerer: turn a level 1 slot into a sorcery point, or points into a level 1 slot. `/cast quickened fire bolt at goblin` uses Metamagic |
| `/land polar` | Circle of the Land druid: after a long rest, choose the land whose spells you have ready |
| `/features wild shape wolf`, `/features wild shape end` | Druid: turn into a beast, and back. `/features` lists the forms you know |
| `/inspire mara` | Bard: give someone Bardic Inspiration (a bonus action), a die they can add when they miss |
| `/flurry goblin` | Monk: Flurry of Blows, two unarmed strikes for a Focus Point (a bonus action) |
| `/features magical cunning` | Warlock: a minute's rite, out of a fight, for half your Pact Magic slots back (once a day) |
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
| `/f` | `/features` |
| `/drink`, `/read` | `/use` |
| `/remove`, `/takeoff` | `/unequip` |
| `/breakfree` | `/escape` |
| `/inspire` | `/inspiration` |
| `/prepare` | `/swap` |
| `/h`, `/?` | `/help` |
| `/rule` | `/rules` |
