# Known issues

For XI Forever Offline **v0.5.0** and **v0.5.7** (TantaSuite 0.1.8 was tried there in the game only briefly).

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

Wayfarers 0.1.8 is an alpha. Please read this before you install.

## What has been tried, and what has not

| Part | In the game | On a test server, no game window | Outside the game, offline |
|---|---|---|---|
| Party Finder, the page of a PNPC | An earlier version, opened | Yes | Yes |
| Everywhere, Forming Parties, Waymarks | No | No | Yes |
| Orders to PNPCs | No | No | Yes |
| Fill my alliance in one area, stopping it, letting them go | An earlier version, nobody came | Yes, 18 together | Yes |
| PNPCs coming from other areas, choosing what for | No | Yes, 18 together | Yes |
| Full party in small fights | No | Yes, Maat with six inside | Yes |
| How a PNPC fights, Target rules | No | No | Yes |
| Marks in the game world | No | They need the game window | Yes |
| Join a Party | No | No | Yes |
| The two repairs for v0.5.7: Ballista and pets | No | No | Yes |

The column "On a test server" is about exactly this version on XI Forever v0.5.0, on 25 December 2026: 75 of 75 checks, and 41 of 41 with PNPCs from other areas. On v0.5.7: Wayfarers ties in with XI Forever's files, and its tests pass with them. The v0.5.7 server starts with it. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7. What Wayfarers does was not checked there point by point.

"Offline" means with a stand-in for the game. It does not show how things look or feel when you play.

## Known limits

- **Other add-ons of TantaSuite:** Camp, and how Sneak Attack and Trick Attack work together, still have bugs. The list for all of them: [Known issues of TantaSuite](https://github.com/SirTanta/tantasuite-releases/wiki/Known-issues).
- After you unload Wayfarers, a part of it can keep running for about two minutes.
- Most PNPCs join only within 10 levels of yours. XI Forever starts its PNPCs at level 1 and they level up as they play, so at a high level there may be nobody near you.
- Beyond 12 PNPCs some may stand still: XI Forever has no place for more to follow you while its own alliance switch is off.
- PNPCs cannot stay with you in Dynamis. XI Forever sends out everybody without an hourglass of the run.
- Marks shown in the game world may stand in the wrong place. This was never checked in the game.
- A PNPC that has just left another party can be refused by the game. The last line then says that one could not join.
- PNPC parties wait until the treasure pool is empty before they leave your alliance.
- Trusts cannot be in an alliance, and on v0.5.0 Classic mates cannot either. Send them home first. New mates are fine.
- On v0.5.7 a resting percentage you set in XI Forever goes before **When it rests** on the page of a PNPC.
- On v0.5.0 the pet of a PNPC fights on after **Stop attack**, also with XI Forever's own "stop". On v0.5.7 it comes back.
- Nobody has tried yet how it goes when you log out and in again with PNPCs in your party. On v0.5.7 XI Forever brings those of your own party back by itself.
- There is no Invite or Dismiss button. See [how PNPCs join you](How-PNPCs-join-you).
- Use one Wayfarers only. If the separate one is still installed, this one does nothing and says **Wayfarers is installed twice**.
- The page Waymarks can still say that marks are not drawn in the game world. That line is old: there is a switch for it.

## If something goes wrong

1. Type `/suite safe`. Every add-on is unloaded.
2. If the tab says **No answer from the server** for longer than ten seconds, restart the game server.
3. If that is not enough, use [Rollback and remove](Rollback-and-remove).

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues

Say that it is about Wayfarers, which version of TantaSuite you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

Please do not send problems with Wayfarers to the XI Forever team.
