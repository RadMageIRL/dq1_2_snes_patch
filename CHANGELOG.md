# Changelog

## v0.4.2 (2027-01-01)

Details are in the README under "Changed in v0.4.2". Both flavors.

- Original behavior, not changed: after the farewell the screen goes dark and the game
  waits for a reset or for the power to be turned off. This was reported as a freeze; it
  is how the Japanese game ends a session. The README now explains it.
- Translation restored, Dragon Quest I: if you stop without recording, the King warns you
  as in the Japanese game: "Your journey resumes where you last recorded it. Is that all
  right?" Yes stops, No goes to the list of scrolls. RPGOne had a second offer to record
  there, with the answers the other way around.
- Script corrected, Dragon Quest II: answering No to the King's "Is it okay to erase
  scroll <name>?" or to his "...you will return to your journey where you last recorded it,
  Okay?" goes to the list of scrolls, as in the Japanese game, instead of to "So you don't
  want to record it..."
- Quality of life, not a translation: "You may now turn off the power." as the last row of
  the farewell, at the six places in both games where the game stops. Neither the
  Japanese game nor RPGOne has this line. It can be left out when rebuilding
  (`--skip quit_power_off_line`).

## v0.4.1 (2026-12-11)

Details are in the README under "Fixed in v0.4.1". Everything below was already in
RPGOne v2.0 except the King's speech, which my v0.1 fix exposed.

- Correction to an earlier note: the v0.1 "victory speech" fix misread the King's
  encouragement as a victory speech (see the v0.1 entry below).
- Dragon Quest I: when you continue a saved game, the King tells you how much experience
  you need for the next level again, and his encouragement reads "You will surely slay
  King Dragon and restore peace to the world!" ("the Dragonlord" in DW) instead of
  saying that you already have.
- Dragon Quest I: the old man with the Staff of Rain (Rain Cloud Staff in DQ) asks for the
  Silver Harp the first time you talk to him, instead of ending the conversation after
  "I want to test your strength."
- Lines that ran past the right edge of the window, with part of the last letters drawn
  on the next row, now fit. Dragon Quest I: the Kol villager's "...the face of the
  hero...," (one comma removed), "It contains the Stones of Sunlight", "Are you a
  descendant of Erdrick?" (DW), the inn's reply when you are short of gold, and eleven
  lines that overflowed only with long hero names. Dragon Quest II: eight lines (DQ: seven)
  that overflowed for everyone (in DW one of two closing ellipses removed) and 13 (DQ: 14)
  that overflowed with long names. Both games: "<name> searched all around...". Line
  breaks only; the words are unchanged.
- Dragon Quest II: replies that started on the row of the previous words (Midenhall
  Castle's gate when the hero is dead, two item gifts with a full bag, and in DQ three
  more) now pause first, as their other branch does; Don Mahone's full-bag reply no
  longer draws its last row over its first.
- Dragon Quest II: in the grounds of Hargon's castle, the person who says "This is
  Midenhall Castle." no longer starts the monsters' battle, the innkeeper greets you
  ("Welcome to the Traveler's Inn...", a new line: RPGOne has none for it), and the
  two monsters say "Ke ke ke ke! You good people had been fooled." before they attack.
  RPGOne's records there pointed one message off.
- Dragon Quest II: records that pointed at Japanese bytes or at other text now point at
  RPGOne's own English for the same message: a record on the Rhone plateau, and the
  staff roll's scenes of Hargon's room, the Rhone shrine, your castle's throne room and
  Leftwyne. No one can be talked to during the staff roll, so those four are not
  visible in play.
- Dragon Quest II (DW): the man who says "...the one to kill Hargon..." asks about the
  Golden Key again when you have it, without printing stray letters.
- Dragon Quest I (DQ): "*: Have you obtained the flute?" no longer starts 14 pixels in.

## v0.4.0 (2026-11-11)

Details are in the README under "Changed in v0.4".

- Companion names (both flavors): the Prince of Cannock's and the Princess of
  Moonbrooke's names come from the whole hero name again, with eight possible names for
  each, as in the Japanese game. RPGOne's version used only the first letter, which gave
  two pairs for most names. DQ: the Japanese names, romanized. DW: the names and the rule
  of the NES Dragon Warrior II. Existing saves keep their companions.
- Item names (DQ flavor): Chain Whip to Chain Sickle, Hade's Shield to Hades' Shield,
  Lithograph to Stone Tablet.
- Battle item list (DQ flavor): the item to the left of the Hades' Shield no longer loses
  its second line.
- Both flavors: the stone tablet's field messages no longer call it the Silver Harp.

## v0.3.0 (2026-11-10)

Details for each fix are in the README under "Fixed in v0.3".

- Corrections to earlier notes: the v0.1 Dragonlord fix changed an unused copy of his
  speech, so it fixed nothing a player sees (the speech in the game already worked), and
  the v0.2 second-prince fix missed the party of three. Both entries below are corrected.
- Dragon Quest II: no more endless conversations after Hargon (Descendant's Orb, a nun);
  the right villager line after Hargon; the curse-removal man's laugh no longer garbles
  his window; two speeches wait for a button again.
- Dragon Quest II: the second Prince of Cannock no longer appears with a party of three.
- Dragon Quest II: the Echoing Flute finds every crest site; all eight Chance outcomes
  work; field spell results wait like the Japanese game; the Item menu no longer changes
  the princess's name; the poison-cure battle script is fixed.
- Dragon Quest II: discarding an item from a dead member's coffin works again (it did
  nothing, and the Leaf of the World Tree repeated its message forever); giving an item
  between two coffins names the right members.
- Dragon Quest II: right numbers for the Beran inn price (DQ), the vault over 65,535 gold
  and "you need N experience" over 65,535.
- Lines that should name the party's leader do so when the hero is dead (19 dialogue
  lines and the field messages for searching, drawers, pots and the trap chest); the
  King of Cannock's line that printed garbage; the princess's reply to the King.
- Item, character and place names made consistent with each flavor's own item list and
  script; two wrong item names (Dragon's Scale, the lottery prize).
- Dragon Quest I (DQ flavor): the Dragonlord's transformation shows RPGOne's own
  translation instead of a fragment of another speech.
- Text: literal codes such as ",60," removed (28 places), item names without trailing
  gaps, the field heal line fits wide names, spelling fixes, possessive apostrophes after
  names (15 lines in each flavor), "died" (DQ1), stray quote codes removed.

## v0.2 (2026-11-09)

- Dragon Quest II: the second Prince of Cannock no longer appears. After he joined you,
  the King of Midenhall repeated his "the prince came looking for you" speech, which put
  a copy of the prince back in the Leftwyne inn; talking to it replayed his joining
  scene. The King now gives his normal greeting, as in the Japanese game. (Corrected in
  v0.3: this covered a party of two and the prince's illness, not a party of three.)
- Dragon Quest II: the Status submenu reads Status / Equip / View instead of listing
  "Status" twice.
- Dragon Quest I: when you bring the princess back, her farewell ends where the Japanese
  game ends it, instead of running on into a second, reworded farewell and kiss.
- Known issues: the Sea Cave graphics report and the untranslated Dragon Quest I ending
  report were investigated and could not be reproduced (details in the README).

## v0.1 (2026-11-09)

First version. One patch per name flavor (DQ and DW) for the original Japanese ROM,
headerless and headered, containing RPGOne's English translation v2.0, mziab's title
screen fix v1.0, and these fixes:

- Dragon Quest II: the Leaf of the World Tree recovery speech no longer loops. The
  message overflowed the game's 256-byte text window with longer names.
- Dragon Quest II: while the Prince of Cannock is ill, lines about him use his own
  name again instead of the princess's, and the hero's name no longer gains extra
  letters.
- Dragon Quest II: item and spell messages name the right party member while the
  party is swapped.
- Dragon Quest II: a princess named Gloria or Samantha no longer erases the prince's
  name at the start of a new game.
- Dragon Quest I: the Dragonlord's offer no longer loops, both answers work, and the
  "What do you say,51,, boy?" line reads "What do you say...". (Corrected in v0.3: this
  changed an unused copy of his speech; the speech the game shows already worked.)
- Dragon Quest I (DQ flavor): the King offers to save at level 30.
- Dragon Quest I (DQ flavor): no "4" before your name with the Princess's Love.
- Dragon Quest I: the King's "You have finally slain King Dragon" speech is reachable
  again. (Corrected in v0.4.1: this was a misreading. The speech is the King's
  encouragement when you continue a saved game, which RPGOne translated in the past
  tense. Its branch follows the Japanese script, but I judged the line by RPGOne's
  English instead of the Japanese, so from v0.1 to v0.4.0 the King congratulated you on
  defeating King Dragon every time you continued a game.)
- Dragon Quest I: the title screen returns to the attract sequence after about a minute,
  as in the Japanese game, instead of about 18 minutes.
