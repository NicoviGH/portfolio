# Manchego Stars – Product Narrative

![Manchego Stars box art](images/box-art.jpg)

## The Problem

People engage in role-playing with their communities for the same reason they engage in theater, improv, and creative writing: to inhabit someone else's skin for a few hours. A shy accountant becomes a silver-tongued bard. A stressed-out nurse becomes a guardian standing between her friends and a god. The table becomes a stage, the dice add stakes, and for a few hours the real world recedes. That release, that freedom to perform and create and surprise each other, is why millions of people play.

Then the campaign ends. The character sheets go in a drawer, and the story lives on only in a group chat and in what each player remembers. There is no way to go back and play it again, and the people who made the story have nothing tangible to remember it by.

As a Product Manager in Tech in 2026, I needed a personal project that would push me to build with AI coding agents. As a TTRPG and video game enthusiast who has played many fan-made games, I jumped on the opportunity to make my own "hack" of an existing game to dip my toes into game development but also stretch my product and technical skills in a fun and engaging way.

## The Solution: From Table to Handheld

The die had been cast, and my challenge was set. How would I immortalize this campaign as a video game with no experience?

### "Good Artists Copy, Great Artists Steal" - Steve Jobs

Jobs said this in the 1996 documentary Triumph of the Nerds when discussing how Apple adapted ideas from Xerox PARC. In product management, copying means blindly replicating a competitor's feature. Stealing means taking a proven user experience, mental model, or workflow and deeply integrating it into a product's own context so it feels native and solves its users' specific problem.

This is how I arrived at my first major product decision: I was going to "steal" the best parts of a beloved video game franchise called Fire Emblem and adapt them into a product that would meet my needs.

Fire Emblem games are already stories about a small company of heroes. Every unit has a portrait, a voice and conversations, and losing one in battle is permanent, which gives each character the same weight a player character has at the table. Their battles are turn-based fights on a grid, the closest thing in video games to a D&D combat encounter.

There was another major practical advantage: the Fire Emblem community had produced a near-complete decompilation of *The Sacred Stones*, which turns the original game into source code an agent can work with like any other codebase.

Manchego Stars (as the group affectionately named the party) turns the campaign into a Game Boy Advance tactics game. Since it's based on existing IP, it is a private, non-commercial ROM hack. The player characters become playable units with their own portraits, classes and dialogue, and the campaign's story becomes 21 chapters.

![The Rime of the Frostmaiden campaign plus AI agents (Claude Code and Gemini's Nano Banana) plus GitHub (the Sacred Stones decomp and FE Repo) equals Manchego Stars](images/equation.png)

*Our campaign, built with Claude Code on the decomp and FE Repo's community art, became Manchego Stars.*

The success test, written into the PRD before any code: a friend sees their portrait and says "That's my character!"

## Key Product Decisions

### Respect the Local Customs

My first instinct was make a hybrid, taking the full ruleset of D&D 5e and cramming it into a Fire Emblem package. It took me less than a week to realize I was building a worse version of two great games. Every D&D rule I added dragged more rules in behind it, and the game stopped feeling like Fire Emblem.

So I pivoted: Intelligent Systems and Nintendo spent years refining how Fire Emblem plays, so I learned from the masters, left their design intact out of respect for that craft, and poured my own care into the part only I could add: the story and characters.

By playing within the bounds of the Fire Emblem sandbox, I ensured the game I was making had some consistency and predictability that I could use to ensure my creative choices still resulted in a great game. That's what Steve Jobs really meant by "stealing", not simply copying but making great ideas and concepts your own.

![Wiki page for Marty the Merry Mushroom, showing his Fire Emblem class, stats, growth rates and inventory](images/marty-wiki.jpg)

*A D&D character on the project wiki, defined entirely in Fire Emblem's own classes, stats and growth rates.*

### I'm Not an Artist, So I Built One

With the combat left untouched, the art became one of the biggest levers for making the game feel like ours. One problem: I'm a product manager, not a pixel artist. Furthermore, making a game for a legacy system like the Game Boy implied some hardware limitations. This presented a creative but also technical challenge I had to tackle. So I built a pipeline that takes character art I generate with Gemini (Nano Banana) and converts it into Game Boy-ready portraits and battle animations, all within the console's 16-color limit. Every party member got their own custom look without me hand-drawing a single frame.

![Portrait pipeline: Braulo's Gemini (Nano Banana) reference art is cropped, mirrored, keyed and downscaled by ref_to_bust.py, quantized to a 16-color portrait, then packed into a GBA tile sheet for the ROM](images/portrait-pipeline.png)

*The portrait pipeline, shown with Braulo's real bust, palette and tile sheet.*

### Tiny Sprites, Big Personality

On the map, every character is a tiny animated sprite squeezed into the Game Boy's shared color palettes. After a brief "build vs buy" analysis with popular pixel art tools (both AI and manual), I decided to build a browser-based pixel editor around the strict hardware limits (16 by 16 pixel grid) and how the game animates each character's movement.

![The browser-based map sprite editor with Braulo's 32 by 32 sprite on a pixel grid, the locked 16-color cast palette, a live preview and the animation frames](images/sprite-editor.png)

*The sprite editor: paint against the locked cast palette, watch the idle animation live, save straight back to the game's file.*

![The party's map sprites in a row](images/map-sprites.png)

*The party on the map, each in a 16 or 32 pixel square.*

### A Fresh Coat of Snow

Designing a fun tactical map is still one of the things AI agents do poorly, so I started from work that already existed. Intelligent Systems had already built dozens of battle-tested maps for *The Sacred Stones*, and the Fire Emblem community has spent years sharing free-to-use art on FE Repo and FEUniverse, from snowy tilesets to monster sprites.

I built "reskin" tooling for both maps and sprites. For maps, the tool takes one of the original game's maps, keeps its layout and terrain exactly as the designers made them, and repaints it with a community tileset.

![An original Sacred Stones map beside its winter reskin](images/map-reskin.png)

*Same layout and terrain, repainted with a community winter tileset.*

The result is maps and characters that look like the places and people from the D&D campaign but play like real Fire Emblem, built on years of level design and art that already worked. Every community artist whose work made it into the game got credited.

### Roleplay as a Service

Writing dialogue turned out to be one of the trickiest parts of the whole project. Every line had to sound like the friend who played that character, but it also had to feel like it came straight out of a Fire Emblem game. I'm no scriptwriter, so I needed a system to get there.

First came the voice bibles. I borrowed the idea from TV writers' rooms, where a "show bible" keeps every writer on staff true to the characters. Each of our characters got a one-pager with how they talk, real lines from our sessions, and a list of things they would never say, so anyone writing for them (human or agent) has something to go off of.

Then I studied how Fire Emblem itself writes. The original game has a very particular rhythm: long cutscenes to open and close a chapter, quick one-liners in the middle of a battle, villains who love the sound of their own voice, and only two short lines of text on screen at a time. I had the agents measure all of it from the original script so our scenes could match.

Finally, I built a dialogue skill to bring it all together. For every scene, the agent pulls up the matching scene from the original game, drafts a few options for each line using the character's voice bible, checks that everything fits on screen, and lets me pick my favorite or rewrite it myself.

![Marty the mushroom talks with Lupin the wolf in a Chapter 4 scene, shown on a Game Boy Advance screen](images/dialogue-gba.jpg)

*Two lines on screen at a time, in each character's own voice.*

It's really an eval for something with no right answer. The voice bibles and the original script tell the agent what good looks like, the checks catch anything that won't fit on screen, and I make the final call on every line. And every time a draft missed, I turned the mistake into a new rule, like banning cheesy dialogue or AI mannerisms. Now when my friends play, they hear their character. See **Voice Bible**.

### Trust, but Verify

With AI agents writing the code, I couldn't review every line myself, so I built the review into the pipeline. Every commit has to pass over 50 checks in a pre-commit hook before it lands, and GitHub Actions runs the same checks again on every pull request. They catch the mistakes agents make most often: docs and data drifting apart, campaign details leaking into the engine code, and changes that would break save files. Each check has its own canary, a test that proves the check still catches what it was built to catch, and over 3K automated tests sit underneath. It's the same shift-left idea I work on at Capital One, applied to my own project: catch the problem at commit time, while it's still cheap to fix.

Trusting the code is one thing, but how could I trust the more subjective parts of this project? I began asking myself questions like "is this level too difficult? Will this still be fun to play if I change X or Y?" After a mini crisis of confidence, I decided I had to find a way to quantify this and get real validation. But I didn't have the time or resources of a major video game studio that could hire playtesters and iterate for months or years, so I turned to synthetic data, the approach teams use when real data is scarce or slow to collect. Self-driving cars log millions of simulated miles before they touch a road, and product teams test flows with synthetic users before real ones see them.

My synthetic players are bots that play the actual game in an emulator. My first plan was to hand the controller to an LLM. We all saw Anthropic's Claude finally beat Pokémon Red, but language models are poor at the exact math of a grid battle, like counting tiles and threat ranges, so their results would have measured how badly the bot played more than how hard the chapter was. The bot I built plays by the game's own numbers instead, reading the same danger zones and battle forecasts a player sees.

![Terminal output comparing each chapter's enemy pressure to its Sacred Stones counterpart](images/difficulty-curve.png)

*Each finished chapter measured against its counterpart in the original game.*

The bot clears each original chapter first, so the original game became the baseline for an eval of my designs and character choices, and I was able to confidently make the game my own. See **Agent Harness** and **Synthetic Playtesting**.

## Stack

| Layer | Technology |
| --- | --- |
| Engine | *Fire Emblem: The Sacred Stones* decompilation (C) |
| Campaign data | YAML, Markdown |
| Build and tooling | Python |
| Maps | Tiled |
| Playtest bot | Lua in the mGBA emulator |
| Agents | Claude Code, with custom skills |
| CI | GitHub Actions |
| Docs | Generated wiki |

## Links

| Resource | URL |
| --- | --- |
| Wiki | [nicovigh.github.io/manchego-stars](https://nicovigh.github.io/manchego-stars/) |
| "What Steve Jobs really meant when he said 'Good artists copy; great artists steal'" (Dan Farber, CNET, 2014) | [cnet.com/tech/tech-industry/what-steve-jobs-really-meant-when-he-said-good-artists-copy-great-artists-steal](https://www.cnet.com/tech/tech-industry/what-steve-jobs-really-meant-when-he-said-good-artists-copy-great-artists-steal/) |
| Fire Emblem: The Sacred Stones decompilation (FireEmblemUniverse) | [github.com/FireEmblemUniverse/fireemblem8u](https://github.com/FireEmblemUniverse/fireemblem8u) |
| FE Repo, the community's graphics repository | [github.com/Klokinator/FE-Repo](https://github.com/Klokinator/FE-Repo) |
| GitHub icon | [Flaticon](https://www.flaticon.com/free-icon/github_25231) |
