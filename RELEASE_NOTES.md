# DIALOLT release notes

> Quest for the Holy Grail: a role-playing world for The Major BBS v10
>
> After Oltima 2000 (1993) by Tessier Technologies, Inc. This version by
> Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section is shipped in the package as
DIALOLT\DIALOLT.RLN.

## v1.0.1 (2026-12-26) Back after 33 years

> The BBS adventure of 1993, written new for The Major BBS v10

The game
- The original world: 20 maps with islands, towns, castles and dungeons,
  635 creatures of 68 kinds, seven dragons with seven rings, and one Holy
  Grail.
- Six classes, six races, 23 weapons, 50 spells made from eight reagents,
  shops, a bank, horses, boats with cannons, thieves, guards and a jail.
- Everybody plays in the same world at the same time: fight side by side,
  trade, share a torch, rob each other, and talk.

New screens
- Keys act at once, no ENTER. Arrow keys and number pad walk.
- Lists to choose from for shops, spells, weapons and things, instead of
  typing names. Each says what a thing costs, does and needs.
- Nine pages of help, high scores for each class, and a list of earlier
  messages.
- Only what changes is sent, so it also plays well on slow lines.

What works differently from 1993
- Without food you lose health with every step, instead of being unable to
  move.
- Experience counts double (a setting; 100 is the original).
- A new level also brings more health and more magic power.
- What you attack strikes back at once.
- Only attacks on good creatures and on players are crimes. A guard who
  touches you takes your gold and jails you, without beating you. After
  three minutes they let you go (a setting).
- The dead can ask the healers to bring them back, and lose the gold they
  carry, not all they own (settings).
- Players below level 3 can't fight or rob each other (a setting).
- You see who stands next to you, even in the dark.
- The dragons can't be scared away or turned into slime.
- The seven rings are used up when somebody brings home the Holy Grail.

Fixed from 1993
- The Wizard's Staff and the Cleric's Rod save magic power, the STEAL spell
  steals, and TOXIC and EXPLODE do real harm.
- Changed worlds are repaired: broken walls, taken money, open doors and
  boats go back when nobody was there for ten minutes (a setting).

For the sysop
- 45 settings on three setup screens inside the game (keys 1, 2 and 3 on
  the main menu). Changes work at once, also for people who play.
- No activation code, no trial period.

Safety
- Every setting and every loaded character is range-checked. The world and
  the high scores are checked with a CRC.
- A DIALOLT.MSG from another version, or a damaged world file, turns the
  game off with an audit trail note instead of stopping the BBS.
- Hanging up saves the character and gives the line back clean.

Testing
- Every build first runs the test suite: every rule, spell and shop, a way
  to finish the quest, and the real module on a stand-in BBS with eight
  callers pressing random keys.
- Ran on a real v10 BBS (release 34, under Wine on Linux) with two callers:
  playing, talking, all settings pages, dropped lines, a restart.
- Not yet tried on a Windows PC, or with more than two real callers.

Good to know
- First public version. 1.0.0 was a test build with the old name, Oltima.
- Characters from the 1993 version can't be used; everybody starts new.
- Two of the dragons, the red one and the purple one, live behind walls
  that only the BREAKWALL spell opens. That is how the original was made.
