# Wayfarers

**Meet the other adventurers of your world, and ask them along.**

For XI Forever Offline **v0.5.0** and **v0.5.7** (TantaSuite 0.1.8 was tried there in the game only briefly).

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

> **This is an alpha and a preview.** An alliance with PNPCs has not been played in the game yet.
>
> **What ran where.** XI Forever v0.5.0: on a test server, with PNPCs and an alliance of 18, without the game's window. v0.5.7: the files were compared, the offline tests ran with them, and the server was started with TantaSuite in it. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7. I have only opened an earlier test build in my own game.

![The Party Finder with the nearest level first](media/wayfarers-finder.gif)

*A drawing with made-up names, not a picture from the game.*

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. How to install it, and the way back: [the TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | Its wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [wiki](https://github.com/SirTanta/gambits-revamped-releases/wiki) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [wiki](https://github.com/SirTanta/squads-revamped-releases/wiki) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [wiki](https://github.com/SirTanta/camp-revamped-releases/wiki) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [wiki](https://github.com/SirTanta/wayfarers-releases/wiki) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [wiki](https://github.com/SirTanta/tantatac-releases/wiki) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [wiki](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

## What it is

Your world has PNPCs: player-like characters with lives of their own, made by the XI Forever team. Wayfarers is one tab in the TantaSuite window that helps you find them, ask them along and give them orders. They can say no, and they tell you why. When you part, they go back to what they were doing.

## Where it comes from

The player NPCs, with their lives, their parties and their talk, are the work of the **XI Forever Offline** team. Wayfarers is only a door to them: a party finder, asking them along, and filling an alliance. Without that team there would be nobody to meet.

Parts of its code come from theirs, and I changed them: from XI Forever Offline's alliance, invitation and camp code, from its party orders, and from the way its own windows talk to the server. The way settings are written to a file comes from **GambitsV2** by **[wildcabbagepatch](https://github.com/wildcabbagepatch)**. XI Forever's server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. **Ashita**, by atom0s and the Ashita team, runs the add-ons. The code I took is GPL-3.0, and so is Wayfarers. Thank you to all of them.

The tab, the search, the gathering and the changes are mine, and so are the faults in them. The XI Forever team did not make Wayfarers and does not support it: please bring problems with it to me, not to them. Files and what was changed: the file LICENSE-AND-CREDITS.md.

It is part of [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases).

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: meet the other adventurers of my world, ask them along, and fill a party or an alliance with them.

## Start here

1. [Install](Install)
2. [Your first time](First-time): find one PNPC and ask it along
3. [How PNPCs join you](How-PNPCs-join-you)
4. The pages of the tab: [Party](Party), [Party Finder](Party-Finder), [Alliance](Alliance), [Everywhere](Everywhere), [Forming Parties](Forming-Parties), [Join a Party](Join-a-Party), [Waymarks and Orders](Waymarks-and-Orders), [Target rules](Target-rules), [Invites](Invites)
5. [The page of one PNPC](One-PNPC)
6. [Chat words and the window](Chat-words)
7. [Rollback and remove](Rollback-and-remove)
8. [Known issues](Known-issues)

## Good to know

- Your own squad mates are not PNPCs. Wayfarers leaves them alone.
- It never moves your character, and never touches a character of another player.
- It does nothing until you load it. When you unload it, your orders, waymarks and target rules are taken back.
- When a server answer is on its way, the line under the page buttons says so. Every press is answered in that same line.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki.

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta and I make this on my own. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The credits, file by file, are in the file LICENSE-AND-CREDITS.md.

The source code of this release is in the file `TantaSuite-0.1.8-source.zip`, beside the download on the [release page of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases). It is under the GPL-3.0, like the release itself.
