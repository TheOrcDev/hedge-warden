# The Hedge Warden

<a href="https://hedge-warden-d57b9189cc.vercel.app"><img src="docs/hedge-warden.webp" width="838" alt="The Hedge Warden: a small hero in a blue hood runs through a golden gate on a sunny stone court, and a giant of stone with antlers of wood stands behind it with its hammer down"></a>

A stone giant slams its hammer down and sends rings of stone blades over the court. Step out of the lane that lights up, and run through the gate in every ring; when the giant kneels, jump into its heart. Twenty gates and four hits on its heart win, three hits on you lose.

**[Play it in your browser](https://hedge-warden-d57b9189cc.vercel.app)**

The Hedge Warden is a 3D game made with [ORC BLOOD](https://github.com/TheOrcDev/orc-blood), an open-source game engine for coding agents ([orcblood.dev](https://www.orcblood.dev)). This is its whole source: take it apart, change it, or make another game out of it.

## Keys
| Key | What it does |
|---|---|
| W A S D or the arrow keys | run |
| Space | jump |
| The mouse, after a click on the picture | look around; Escape frees it again |
| R | begin again, at any time |
| Any of these keys, Enter or a click | begin, on the title |
| Space, Enter or a click | play again after the end |
| M | sound on and off |

You need a computer with a keyboard and a current Chrome, Edge or Brave. There is no version for phones yet.

## Run it from the source
You need Linux on x86-64, a Mac with Apple silicon, or Windows 10 or 11 on x86-64, with Node 22 or newer and Git. First the engine's command, `orc`, in the version this game was made with:

```sh
git clone https://github.com/TheOrcDev/orc-blood
cd orc-blood
git checkout -q v0.12.0          # the released version 0.12.0
npm install -g ./cli             # makes the command `orc`; keep this folder
orc doctor --install             # fetches the tools, about 480 MB (Windows: 950 MB)
cd ..
```

Then the game:

```sh
git clone https://github.com/TheOrcDev/hedge-warden
cd hedge-warden
orc open                         # play it in your browser, Ctrl+C ends it
orc check                        # checks everything a program can judge, and plays the kept games in plays/
```

If npm may not write there (EACCES), leave its line out and write `node ../orc-blood/cli/orc.mjs` wherever it says `orc` (inside `orc-blood` itself: `node cli/orc.mjs`). The [ORC BLOOD README](https://github.com/TheOrcDev/orc-blood#from-nothing-to-a-game) says more about setting it up.

## Change it with your agent
Start your coding agent in the `hedge-warden` folder, tell it to read `AGENTS.md` first, and say what should be different, for example:

> Let the giant send two rings at once in the last third, and let rain fall on the court.

The rules are in `game/game.blood`, the giant in `game/warden.blood`, the hero in `game/hero.blood`, and the models in `assets/`.

## How it was made
An AI agent made this game from one written prompt with ORC BLOOD; its graphics were then rebuilt by other AI agents, with models sculpted in [Bloodshot](https://github.com/anomalyco/bloodshot).

The scripts for the models are not in this repository. The engine makes the sounds from numbers while the game runs.

The copy of the engine in `engine/` is ORC BLOOD 0.12.0, unchanged.

## Licence
The Hedge Warden is under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like. A few parts of the engine are taken from others and keep their own licence: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Who made what is in [CREDITS.md](CREDITS.md).
