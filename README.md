# Dragon Quest I+II (SFC) English, Fixed

One patch for the original Japanese *Dragon Quest I+II* (Super Famicom) that applies
RPGOne's English translation v2.0, mziab's title screen fix, and my fixes for the bugs
players have reported in that translation, including the Leaf of the World Tree
softlock in Dragon Quest II.

If you know Rod Mérida's DQ1n2Fix patch (2021, DQ names only): since v0.3 this patch
also fixes most of the bugs his patch fixes, such as the endless conversations after
Hargon, the princess's name changing in the Item menu, the second prince with a party of
three, the vault amounts and the Beran inn price. It also fixes bugs that are still in
his patch: the Echoing Flute after the first crest, the Chance spell, and the Dragon
Quest I Dragonlord's transformation text. His renames, name generator, splash screens
and font changes are not part of this patch. See [Credits](#credits).

---

## Most of this is someone else's work

**RPGOne Translations and EvilTeam Traduções translated these games.** Every line of
English you read is theirs. Their full credits, from their v2.0 readme, are listed
under [Credits](#credits) at the end of this page.

**mziab fixed the broken Dragon Quest I title screen in 2012.** That fix is his. It is
included unchanged, byte for byte, and this patch applies it before anything of mine.

Their wording is kept. The exceptions are listed below: a stray digit in the Princess's
Love message, a new menu word, "View", in the Dragon Quest II Status menu, and in v0.3
spelling mistakes, names that disagree with the same flavor's own item list or with the
rest of its script, and a few broken lines rebuilt from RPGOne's own wording. In v0.4:
the companions' names and three item names in the DQ flavor. In v0.4.1: the King's
encouragement when you continue a Dragon Quest I game, worded as the Japanese line means
it, one new line for an innkeeper RPGOne left untranslated, and a comma and an ellipsis
removed where a line ran past the window. In v0.4.2: the Dragon Quest I King's warning
before you stop without recording, restored from the Japanese, and one short line of my
own that is in neither script, "You may now turn off the power." Everything else I
changed is code, pointers, control bytes, line breaks, or which name a line prints.

---

## What this patch fixes

Each fix below says what you see, why it happens, and what I changed. "Both flavors"
means the DQ and DW versions of the translation; a few bugs exist in only one of them.

The screenshots show the DQ flavor in Mesen 2, with the hero named Rad: RPGOne v2.0 with mziab's fix on the left,
this patch on the right. Some were taken with a test build that starts the message directly,
so the scene around the text is not always where it happens in the game.

### Dragon Quest II: the Leaf of the World Tree softlock (both flavors)

**What you see.** After the Prince of Cannock falls ill at the Beran inn, feeding him
the Leaf of the World Tree starts his recovery speech, then the text box loops forever
or the screen goes black, and the game has to be reset. Reviews tied it to his name being longer than 4 letters.

**Why.** The game builds each message into a 256-byte buffer and draws it with an
8-bit index (`INC $C9` at `$00:B22F` and elsewhere), so anything past byte 255 wraps
back to byte 0. The Japanese text never came close. The English recovery speech names
the prince four times and the hero once before RPGOne's split, which they added to stay
under the limit, but the split itself sits right at the edge. With the hero named "AAA",
"Kain" ends it at byte 245; "Rolando" puts its last two bytes at 256 and 257, the game
reads the jump address from the start of the buffer instead, and it loops. In the DQ
flavor it overflows once four times the prince's name plus the hero's name reaches 30
letters: Rolando or Anthony with almost any hero name, Arthur or Square with a hero
name of 6 letters or more. Kain and the 5-letter names never reach it on their own,
but in v2.0 the swap bug described below can lengthen the hero's printed name during
the illness, which pushes more combinations over.

**What I changed.** I moved RPGOne's split earlier in the same message, to the page
break after "has recovered!", and shifted the text between the old and new split by
five bytes. Nothing outside the message moves. With 8-letter names for everyone, the
two parts now come to at most 168 and 149 bytes.

![Before and after, with the hero named Rad and the prince Rolando: in RPGOne v2.0 the screen goes black after "It was wrong of me to tell you not to worry." and the game hangs; with this patch the speech goes on to "Rolando: Now let's go!"](screenshots/leaf-softlock.png)

### Dragon Quest I: the Dragonlord (DQ flavor; corrected in v0.3)

**A correction first.** Versions 0.1 and 0.2 of this page said that the Dragonlord's
offer looped and printed "What do you say,51,, boy?", and that this patch fixed it.
That is true of a copy of his speech in bank `$01` (`$01:CB37`), but the game never
shows that copy. The conversation you actually have is RPGOne's version in bank `$32`
(`$32:E518` DQ, `$32:E5CC` DW), and it already works in v2.0. The v0.1 change to the
unused copy is harmless and stays in the patch, but it fixed nothing a player could see.
The screenshot that showed it came from a test build and has been removed.

**What you see.** If you refuse his offer twice, the text between the two battles is a
fragment of his "accept" speech ("u half of the world of darkness! Now your journey is
over... WA HA HA HA!"), and none of the transformation's sound effects play.

**Why.** The game finds that text through a pointer in the code (`$00:9186`). RPGOne
moved the scene to bank `$32` and updated the pointer in the DW flavor, but in the DQ
flavor it still points at the Japanese address, where other text now sits. RPGOne's DQ
translation of the scene (`$32:EA3E`) was never shown, and its line breaks were never
finished.

**What I changed.** The pointer now leads to a copy of RPGOne's DQ scene ("King Dragon's
form gradually disappears... What! King Dragon's true form is revealed!") with the line
breaks of their DW version. The story flags and sound effects are the Japanese game's.

### Dragon Quest II: names swapped while the prince is sick (both flavors)

**What you see.** While the prince is ill, people talk about "Prince Linda", his
father says the princess has been cursed, and the hero's name can grow extra letters
on the end. Item messages can name the wrong party member.

**Why.** When the prince falls ill the game swaps his party slot with the princess's,
including their names. RPGOne widened names from 4 letters to 8 and moved them, but
three things were left behind:

1. The swap routine (`$1B:A521`) still swaps 5 bytes at the old Japanese addresses
   `$0176` and `$017B`. In the new layout those bytes are the end of the hero's name
   and the start of a copy of the prince's, so a hero named `ABCDEFGH` turns into
   `ABCDEolandFG` during the illness.
2. The Japanese script names the prince by who he is (a fixed copy at `$0189` that
   never swaps). About 30 of those lines were changed to his party slot (`$015F`),
   which holds the princess's name while he is ill. The DW flavor kept the right one
   in the sickbed scenes; the DQ flavor did not.
3. Two name lookups, the lead party member's name (`$09:994A`) and an item or spell
   target's name (`$00:BCAF`), mix slot names with fixed names, so they name the wrong
   person while the slots are swapped.

**What I changed.** I removed the 5-byte swap, since nothing needs those copies once
the readers use the 9-byte slot names. I pointed both lookups at the slot names, the
way the Japanese ones work. I changed the lines that mean the prince himself back to
`$0189`, as the Japanese script has them: 34 lines in the DQ flavor, 27 in DW. I left
the lines that really are about a party slot alone: battle messages, and the level-up
advice that shows that slot's experience.

### Dragon Quest II: the prince's name lost at a new game (both flavors)

**What you see.** With some hero names the princess is named Gloria or Samantha, and
then the prince's name prints as "ha" or as nothing in the Leaf scene, item messages,
and anywhere else that names him directly.

**Why.** RPGOne put a 9-byte copy of the princess's name at `$0183`, six bytes before
the prince's fixed name at `$0189`. A princess name of six letters or more runs past
it and overwrites the start of his name.

**What I changed.** That copy is no longer written; nothing reads it once the slot-2
text uses the princess's slot name. A new game with "Samantha" now keeps "Conan" intact.
Saves made with v2.0 keep whatever was stored; renaming the prince from the load
screen rewrites it.

### Dragon Quest II: a second Prince of Cannock (both flavors)

**What you see.** After the prince joins you at the Leftwyne inn, he can be standing in
the inn again while he is in your party, and talking to him plays his joining scene a
second time. RPGOne's readme calls this the "clone prince", partly fixed in v2.0.

**Why.** The King of Midenhall picks what to say with a list of checks. In the Japanese
script every case where the prince has already joined goes straight to "You've returned
safely" (`$14:802B`). RPGOne's pointers for those cases land five bytes early, on the
check before it. So once Cannock has told you that the prince left for Midenhall, the
King repeats "A short time ago, the Prince of Cannock came looking for you" and sets the
flag that puts the prince in the Leftwyne inn. There are four such pointers: a party of
two and the prince's illness (`$14:8004`, `$14:8024`), and two for a party of three
(`$14:81A2`, `$14:81A8` in the DQ flavor, one byte earlier in DW).

**What I changed.** Pointed all four at the greeting, as the Japanese script does.
v0.2 fixed only the first two and said the bug was gone; with the princess in the party
the King still repeated the speech. v0.3 fixes the other two. Visiting the King alone
after Cannock still gives you that speech, which is how the prince gets to Leftwyne in
the first place.

![Before and after: in RPGOne v2.0 the prince stands in the Leftwyne inn while he is in the party; with this patch the inn is empty](screenshots/second-prince.png)

### Dragon Quest II: "Status" twice in the Status menu (both flavors)

**What you see.** The Status submenu lists Status, Equip, Status.

**Why.** RPGOne's line list for that window (`$31:8380`) points the third row at the
window's own title line. The Japanese option means "view strength".

**What I changed.** Added a line " View" in free space at `$31:FF00`, the same width as
the other rows, and pointed the third row at it.

![Before and after: the Status submenu reads Status, Equip, Status in RPGOne v2.0 and Status, Equip, View with this patch](screenshots/status-menu.png)

### Dragon Quest I: no save at level 30 (DQ flavor)

**What you see.** At the maximum level the King says you are strong enough to defeat
the Dragonlord and never asks to record your journey.

**Why.** In the Japanese script that line ends with a wait and runs straight into the
save question. In the DQ flavor it ends the message instead (`$01:B8B1`). The DW
flavor has it right.

**What I changed.** That one byte, so it waits and continues into the save question.

![Before and after: at level 30 the King ends after "Certainly you can defeat King Dragon now!" in RPGOne v2.0; with this patch he goes on to "Shall I record your journey"](screenshots/level-30-save.png)

### Dragon Quest I: a "4" before your name with the Princess's Love (DQ flavor)

**What you see.** "I hope that you are safe, 4Name."

**Why.** A stray `$05`, the digit 4, before the name in that line (`$01:8749`).

**What I changed.** Removed it.

![Before and after: "I hope that you are safe, 4Rad." in RPGOne v2.0, "I hope that you are safe, Rad." with this patch](screenshots/princess-love.png)

### Dragon Quest I: the King when you continue a saved game (both flavors; corrected in v0.4.1)

**A correction first.** Versions 0.1 to 0.4.0 of this page called this "the King's
victory speech" and said this patch made it reachable. That was wrong. The speech is the
King's encouragement when you continue a saved game: in the Japanese script he says that
you will surely defeat King Dragon and restore peace, and that everyone is waiting for
that day. RPGOne translated it in the past tense ("You have finally slain King Dragon,
and returned peace to the world!") and pointed the branch past it. In v0.1 I pointed the
branch back at it, as the Japanese script does, but read the speech from RPGOne's
English instead of the Japanese. So from v0.1 to v0.4.0, every time you continued a
game, the King congratulated you on a victory you had not won yet and then greeted you a
second time. A player reported it on GitHub.

**What you see.** When you continue a saved game, the King greets you but never tells you
how much experience you need for the next level, as he does when you talk to him.

**Why.** His greeting for a continued game (`$01:BD10` DQ, `$01:BD20` DW) follows the
Japanese order: greeting, encouragement, the experience you need, then "When your level
has risen, come back and see me." Besides skipping the encouragement, RPGOne's next line
(`$01:BDCB` DQ, `$01:BDDE` DW) prints the greeting again where the Japanese script
prints the experience line.

**What I changed.** The branch still leads to the encouragement, now worded as the
Japanese line means it: "You will surely slay King Dragon and restore peace to the
world!" and "Everyone is waiting for that day." ("the Dragonlord" in DW). The next line
prints RPGOne's own experience line, the one the King uses when you talk to him.

![Before and after, after continuing a saved game: in RPGOne v2.0 the King says "When your level has risen, come back and see me" without the experience needed; with this patch he says "You will surely slay King Dragon and restore peace to the world!", then how much experience you need](screenshots/king-continue.png)

### Dragon Quest I: the princess says goodbye twice (both flavors)

**What you see.** When you carry the princess back to the King, she gives you the
Princess's Love and says goodbye, then keeps talking with one of the lines she has for
later (such as "I will continue to support you" or "Do you fantasize about me?"), and
the kiss jingle can play again.

**Why.** In the Japanese script her farewell ends the message. In RPGOne its last line
ends with a wait instead of an end (`$01:C057` DQ, `$01:C07D` DW), so the game keeps
reading into the next message, a different set of her lines that the script reaches
on its own through another branch.

**What I changed.** That one byte, so the message ends where the Japanese one does. The
other branch still reaches those lines, as in the Japanese game.

![Before and after: in RPGOne v2.0 the princess keeps talking after her farewell ("Rad... Do you fantasize about me?"); with this patch her farewell ends at "Now then, Rad..."](screenshots/princess-farewell.png)

### Dragon Quest I: the title screen (both flavors)

**The broken banner.** On real hardware and accurate emulators the DQ1 title shows
the Japanese banner, because RPGOne's routine copies the English tiles to video
memory while the screen is drawing, when the hardware ignores the writes. mziab's fix
splits the copy across four vertical blanks. It is included unchanged.

**The idle timer.** If you leave the DQ1 title alone, the Japanese game returns to
the attract sequence after about a minute. With RPGOne's patch it waits about 18
minutes. Their hook at `$2C:80FC` overwrote four bytes of a five-byte pair of
instructions and left the fifth behind, so the CPU ran it as a different instruction
and the wait loop started from 0 instead of 3,100 frames. I restored the missing
`LDY #$0000` in a small stub and turned the leftover byte into a `NOP`.

### Fixed in v0.3

For v0.3 I compared RPGOne's script with the Japanese one wherever a line can go wrong:
its control codes, pointers and the names it prints. Each fix below follows the
Japanese script, or RPGOne's own text in the other flavor or elsewhere in the same one.
Both flavors unless marked.

**Conversations that never end, or end too early (Dragon Quest II)**

- After Hargon, the Descendant's Orb asked its question forever: answering Yes ran on
  into the No text, which asks again.
- After Hargon, a nun repeated "Thanks to you, the people have been saved." forever (DQ).
- After Hargon, one villager line began with the end of an unrelated line ("...open that
  treasure chest!") in DQ, or with 32 blank spaces in DW.
- The curse-removal man's "Heh heh heh..." was drawn over the first line of his window.
- The King of Midenhall's "I can never count on you." and the thief's apology (DQ) ran
  straight into the next speech without waiting for a button.

**Spells and items (Dragon Quest II)**

- The Echoing Flute echoed only until the first crest was found, then never again at
  the other four crest sites.
- Chance: three of its eight outcomes broke. "The monsters flee" and "everyone recovers"
  ended the battle after the casting line, with no experience and the battle music left
  playing. "Confusion" confused one monster and printed a stray "damage!", and a confused
  monster's attack could print garbled Japanese and end the battle. All eight now work
  as in the Japanese game, and the recovery lines name each party member instead of the
  caster twice.
- Field spells: after a Heal-type spell you pressed the button twice before the result
  instead of once. Every spell result now waits where the Japanese game waits.
- Opening the Item menu could overwrite the 7th letter of the princess's name, and saving
  kept it.
- The battle script for curing poison had the same slip as Chance. No spell in the battle
  menu reaches it, so it was never seen; it is fixed anyway.
- Discarding an item from a dead member's coffin did nothing: no message, and the item
  stayed. Discarding the Leaf of the World Tree that way repeated its message forever.
  The message ended before its text instead of after it; it now ends as in the Japanese
  game, so the item is discarded and the leader is named as the one who does it.

**Numbers (Dragon Quest II)**

- Beran inn: "One night is N gold." printed a leftover number instead of the price (DQ).
- Vault: deposits and balances over 65,535 gold printed wrong. They now print in full,
  and the balance has its own line so that large amounts fit.
- "To reach the next level, you need N experience" printed wrong numbers over 65,535,
  which the princess reaches from level 29. DW also printed "1234experience" without a
  space.

**Names**

- Lines where the Japanese script names the party's leader but the English one named
  the hero now name the leader, so a dead hero is no longer welcomed back or sent off:
  kings, priests and villagers (19 lines), and searching, drawers, pots and the trap
  chest in the field. The trap chest named whatever an earlier item or spell had left
  behind, or printed garbage.
- The King of Cannock's "Well &lt;name&gt;, seek out my son" printed garbage instead of the
  name.
- When the princess first meets the King of Midenhall, her reply was labelled with the
  prince's name.
- Giving an item from one dead member's coffin to another's named a dead member as the
  one doing it (DQ), or had the two coffins the wrong way round (DW). The leader now
  moves it, from the giver's coffin to the receiver's.
- Names that disagreed with the flavor's own item list or the rest of its script. DQ:
  Golden Key to Gold Key, Staff of Rain to Rain Cloud Staff, Fighter's Ring to Warrior's
  Ring, Magic Loom to Sacred Loom, Eye of Malroth to Statue of Evil, Dragon's Bane to Bell
  Amulet (one line), Gwaelin to Laura, "the Dragonlord's hand" to "the King Dragon's
  hand". DW: Holy Water to Fairy Water, Haukness to Hauksness.
- Wrong items named: wearing the Dragon's Scale gave "You're already wearing the Bell
  Amulet" (DQ), and the lottery's fourth prize was announced as the Dragon Scale but gives
  the Dragon's Bane (DW).

**Text**

- RPGOne's literal codes such as ",60," and ",fe" printed as text in 28 places (23 in DW).
- Dragon Quest I: "you've di... in battle" reads "died" (DQ).
- Six item names ended in a menu line break that showed as a gap in messages ("Iron Axe
  !", DQ); the DW name "Evil Shield" had a double space.
- The field line "&lt;name&gt;'s wounds were healed!" ran off the window with wide 8-letter
  names. It now breaks after "wounds", as RPGOne's battle version does.
- Spelling: miracle, "far too", retrieve, possession, "your arrival", forward (DQ), and
  "to reach" after a name (DQ).
- Possessives after a name had no apostrophe, such as "Rolandos complexion" and
  "&lt;name&gt;s coffin" (15 lines in each flavor).
- A stray quote code played an extra talk sound in the middle of 13 DQ and 12 DW lines.

### Changed in v0.4

**The companions' names (both flavors)**

- **What you see.** In RPGOne's translation the Prince of Cannock's and the Princess of
  Moonbrooke's names depend only on the first letter of the hero's name. With a
  capitalized name there are in practice two pairs: Rolando and Linda for A to M, Kain
  and Maria for N to Z. In the Japanese game the names come from the whole hero name, with eight
  possible names for each companion, so all 64 pairs can occur.
- **Why.** RPGOne kept the Japanese code that adds up the letters of the hero's name, but
  replaced the two name lookups with routines that check only the first letter.
- **What I changed.** The names are picked from that sum again, as in the Japanese game.
  The DQ flavor uses the eight Japanese names for each companion, romanized: Rand, Kain,
  Arthur, Conan, Cookie, Tonnura, Sukesan and Paulo for the prince; Airin, Maria, Nana,
  Akina, Purin, Maiko, Linda and Samantha for the princess. Kain, Arthur, Conan, Maria,
  Nana, Linda and Samantha are RPGOne's own spellings. The DW flavor uses the names and
  the rule of the NES *Dragon Warrior II*: Bran, Glynn, Talint, Numor, Lars, Orfeo, Artho
  and Esgar; Varia, Elani, Ollisa, Roz, Kailin, Peta, Illyth and Gwen. A hero name that the
  NES game accepts gets the same companions there. The names are chosen once, when a new
  game starts, so existing saves keep their companions.

**Item names (DQ flavor, and one fix in both)**

- "Chain Whip" is now "Chain Sickle": the Japanese weapon is a chain sickle, and the DW
  flavor already calls it that.
- "Hade's Shield" is now "Hades' Shield", and menus show it on two lines ("Hades'" /
  "Shield"). As one 13-character line it filled the right column of the battle item
  list, and the item to its left lost its second line ("Chain Whip" showed only "Chain").
  RPGOne v2.0 has the same problem.
- "Lithograph" is now "Stone Tablet", which is what the Japanese name means. It still fits
  on one line in every menu.
- Both flavors: the stone tablet's field messages called it "Silver Harp". They now use
  its own name ("Tablet of Erdrick" in DW). I found no way to get this item in normal
  play, so few players can have seen this.

### Fixed in v0.4.1

The first three were reported on GitHub; the rest turned up when I checked every
conversation in both games for the same kind of problem as the third, and while
looking into what that check found. Both flavors unless marked. One of these was my own
mistake (the King, from v0.1); everything else was already in RPGOne v2.0.

**The King when you continue a saved game (Dragon Quest I)**

- He now tells you how much experience you need for the next level, and his
  encouragement no longer says that you have already slain King Dragon (the Dragonlord
  in DW). RPGOne's text never showed the experience needed on Continue and had the
  encouragement in the past tense, but skipped it; my v0.1 fix made it appear. See
  "Dragon Quest I: the King when you continue a saved game" above.

**The old man with the Staff of Rain (Dragon Quest I; Rain Cloud Staff in DQ)**

- **What you see.** The first time you talk to him, he says he wants to test your
  strength and the conversation ends. Only the second time does he ask you for the
  Silver Harp.
- **Why.** RPGOne split his introduction into two windows with a jump, because the
  whole introduction does not fit the game's 256-byte text buffer with long names. The
  game shows the introduction as a sub-message, and a jump inside a sub-message ends the
  whole conversation, so his request for the harp, which comes after it, was never
  reached on the first talk.
- **What I changed.** The jump now goes to a 9-byte stub in free space (`$01:FEF0`) that
  shows the same line and then goes on to his request. No text changes. Bringing him the
  harp works as before.

**Text that runs past the edge of the window (both games)**

- **What you see.** In Kol, a villager says "...when a beautiful woman looks upon the
  face of the hero...," and the comma is cut at the right edge of the window, with the
  rest of it drawn at the start of the empty row below. A few other lines do the same,
  most of them only with a long hero name, where the end of the name lands on the next
  row.
- **Why.** RPGOne's text has no word wrap. Each letter is drawn at a running position,
  and a letter that ends past the 209-pixel row is drawn at the start of the next row.
  The lines below are too wide for that, every time or with a wide 8-letter name (rows
  after the first also start 4 pixels in).
- **How I found them.** In Mesen 2, every conversation in both games, every branch of
  it, the shops, the inns and the item keeper, with the game's own drawing position
  logged after every letter. The hero was named "mmmmmmmm" (88 pixels, the widest name
  you can enter); in Dragon Quest II the Prince and the Princess had the widest names the
  game can give them, since you do not name them yourself.
- **What I changed.** Only where a line passes the edge, and only the line breaks, so
  every line keeps its words: one comma removed (Kol) and, in DQ, one space before a
  comma. For everyone: the Kol villager; "It contains the Stones of Sunlight..." (the
  Stones of Sunlight shrine); "Are you a descendant of Erdrick?" (DW); and at an inn,
  "I'm terribly sorry.." when you are short of gold, which started on the question's row
  and now starts on its own. With long names: the sage at the rainbow bridge ("<name>,
  when rain and sun join..."; the blank row in that speech goes so the window keeps four
  rows), your answer in the ending, the old man in Kol after you have Erdrick's Sword
  (Roto's Sword in DQ), "<name>, you are a true hero", the Staff of Rain old man's "You
  are wonderful <name>!", the prayer "the hero of legend, <name>!", "<name>, please be
  careful." (two people), Gwaelin's "Now then, <name>..." (DW), the item keeper's "<name>
  has anymore belongings." and a shop's "<name> doesn't have an items!" The last two are
  in a script both games share, so they are fixed in Dragon Quest II too.
- **Dragon Quest II.** For everyone: "The stories of your accomplishments...", "The armor
  disappeared unnoticed...", "You will certainly become happier...", "My husband is
  always so drunk...", "Peace has returned to the world.", "The King has turned up
  missing...", "You defeated Hargon at long last!" and, in DW, "Pl...Please forget what I
  said......" (one of the two closing ellipses removed). With a long hero name: 13 more
  lines (14 in DQ), such as "So you are Prince <name> of Midenhall, and Prince <name> of
  Cannock." and "Until we meet again, <name>!"; in DQ also "Father, it's me, Samantha!",
  the one line a companion's name is long enough to push past the edge. Line breaks
  only, as above.
- **Search, both games.** "<name> searched all around..." ran past the edge with names
  wider than about 81 pixels. The break now comes after "searched". After the Search
  behind the throne in Dragon Quest I, "You felt a breeze coming from the back of the
  throne." now takes two rows instead of three, so the window keeps four rows.
- **Replies that started on the previous row (Dragon Quest II).** A few replies begin with
  the speaker's mark right after the previous words, on the same row, because the branch
  that leads to them skips the pause the other branch has: at the gate of Midenhall
  Castle when the hero is dead ("Welcome to Midenhall Castle!*: Oh!"), and when Rouge
  Fastfinger or Don Mahone give you an item while your bag is full ("...I'm sorry.*: You
  guys have too many items."). In DQ also after two of the King of Midenhall's lines
  ("...of killing Hargon..." and "He hasn't come back here.") and a man's "...the one to
  kill Hargon..." when you have the Golden Key. Each now pauses first, as the other
  branch does. Don Mahone's reply then showed a second problem: it has five rows after
  one speaker mark, and the window only scrolls to a speaker mark, so the fifth row was
  drawn over the first. Its first two rows now share one row ("I'm sorry, you're
  carrying"), so the reply fits the window's four rows.
- In everything I checked (every conversation in both games, their shops, inns and item
  keepers, and the Search messages), every line now fits with any name you can enter.

**Text pointed at the wrong message or left on the Japanese bytes (Dragon Quest II)**

- **What you see.** In the grounds of Hargon's castle, talking to the wrong person starts
  a battle, and a few other people show garbled letters or a line that belongs to
  someone else. Each person on a map has a record that says where their text is. The
  Japanese game often gives several records the same message; RPGOne translated the
  message and updated some of those records but not all, or updated them one message
  off.
- **The grounds of Hargon's castle.** There are people there you cannot see who talk as
  if you were at home ("This is Midenhall Castle.", an inn, an item shop), and two
  monsters who say "Ke ke ke ke! You good people had been fooled..." and attack. RPGOne's
  records there were one message off: the voice that should say "This is Midenhall
  Castle." (Laurasia in DQ) said the monsters' speech and started their battle, the
  innkeeper said "This is Midenhall Castle.", and the two monsters started on the second
  page of their speech, skipping "Ke ke ke ke! You good people had been fooled." Each
  record now points where the Japanese game's does, so only the two monsters start the
  battle. RPGOne has no English for the innkeeper's greeting, so it gets the one new line
  of English in this version, in RPGOne's usual inn wording: "Welcome to the Traveler's
  Inn..."
- **RPGOne's existing English, pointed at.** A record on the Rhone plateau now says "This
  is Midenhall Castle." (Laurasia in DQ), as the same Japanese message does elsewhere.
  The staff roll at the end of Dragon Quest II shows the people of several places, and
  four of its scenes had records on Japanese bytes or on other text: Hargon's room
  (Hargon's "Who's there?..."), the Rhone shrine (its nun), your castle's throne room
  (the dancer, the maids and the King, the same people as in the false throne room in
  Hargon's castle) and Leftwyne (a man startled while relieving himself, whose record
  pointed one bank off, into other text). Each now points at the English RPGOne wrote for
  the same message elsewhere. No one can be talked to during the staff roll, so these
  are not visible in play; they make the data match the Japanese game. No new text.
- **The Golden Key question (DW).** A man who says "...the one to kill Hargon..." should
  then ask about the Golden Key if you have it. RPGOne's DW text lost the first byte of
  that item check, so three stray letters were printed and the question never came. The
  check is back, as in DQ and the Japanese game, with the pause before the question.
- **How I checked it.** I have no save that late in the game, so I placed the party in
  the grounds of Hargon's castle directly in Mesen 2 and talked to each of these people,
  on this patch and on RPGOne v2.0, in both flavors. The staff roll was run in Mesen
  with the button pressed throughout: it shows these scenes, and no one can be talked to.

**A line that started a little to the right (Dragon Quest I, DQ flavor)**

- "*: Have you obtained the flute?", after "...the Fairy Flute from my son.", started
  14 pixels in because of two stray bytes before it that print as blanks. They are
  skipped now; DW never had them.

### Changed in v0.4.2

A player reported on GitHub that the game freezes when you tell the Dragon Quest I King
that you want to stop. That is not a freeze (see
[below](#when-you-stop-playing-reset-or-turn-off-the-power)), but comparing the
conversation with the Japanese script turned up a lost warning and two answers that lead
to the wrong place. Both flavors, and all of it was already in RPGOne v2.0.

**Original behavior, not changed: the game stops after the farewell (both games)**

- After the last farewell the game goes dark and waits for a reset. The Japanese game,
  RPGOne v2.0 and every version of this patch run the same code there. I left it alone.

**Translation restored: the King's warning (Dragon Quest I)**

- **What you see.** If you do not record your journey and then say that you want to stop,
  the King asks "Would you like to record the events of your journey before returning?"
- **Why.** In the Japanese script he warns you instead: the record of your journey will go
  back to where you last wrote it down, is that all right? Yes says goodbye, and No takes
  you to the list of scrolls. RPGOne has a second offer to record there, with the two
  answers swapped to match, so nobody tells you that you are about to lose your progress.
  Their Dragon Quest II script has the warning.
- **What I changed.** He now says "Your journey resumes where you last recorded it. Is that
  all right?", close to the words RPGOne uses for the same line in Dragon Quest II, and the
  answers lead where the Japanese ones do. Note that **Yes now means stop** and No means
  record after all; before this version it was the other way around.

![Before and after: in RPGOne v2.0 the King asks "Would you like to record the events of your journey before returning?"; with this patch he says "Your journey resumes where you last recorded it. Is that all right?"](screenshots/king-warning.png)

**Script corrected: answering No to the King (Dragon Quest II)**

- **What you see.** Two of the King's questions take No the wrong way. If you choose a
  scroll that holds another hero's journey, he asks "Is it okay to erase scroll <name>?"
  And if you are about to stop without recording, he says that you will return to where you
  last recorded your journey, "Okay?" Answer No to either one, and he says "So you don't
  want to record it..." and asks whether you want to go on without a break.
- **Why.** Both No answers (`$14:87B3` and `$14:8926`) point at the wrong line. In the
  Japanese script they lead to the list of scrolls, so that you can choose another one, or
  record after all. RPGOne's own copies of this conversation for the priests and the
  Descendant's Orb have it right.
- **What I changed.** Those two addresses, so No leads to the list of scrolls. No text
  changes, and Yes does what it did before. Answering No never wrote over a scroll, in any
  version.

**Added by this patch, not a translation: "You may now turn off the power." (both games)**

- **What you see.** A last row under the farewell, at all six places where the game stops:
  the King in Dragon Quest I, and in Dragon Quest II the King (two versions of his
  farewell), the priests (two) and the Descendant's Orb.
- **Why.** Neither the Japanese game nor RPGOne says that you may switch off now, which
  was obvious in 1993 and is not today. The NES *Dragon Warrior* had such a line in the
  same place.
- **What I changed.** Only that row is new. The farewells keep RPGOne's words; the Dragon
  Quest I King's filled all four rows, so his line breaks moved to make room. The game
  stops exactly as before. If you would rather not have the line, rebuild with
  `--skip quit_power_off_line`.

![Before and after the farewell: in RPGOne v2.0 the dark screen ends with "I shall await your return, Rad!"; with this patch a last row says "You may now turn off the power."](screenshots/farewell.png)

---

## When you stop playing: reset or turn off the power

In both games, the people who record your journey ask whether you want to continue. If you
say no, they say goodbye, the screen goes dark, and their last words stay up while the
music plays. **This is not a freeze, and nothing is wrong with your game or emulator.** It
is how the original game ends a session: it waits there for good and ignores the
controller. Reset the console or turn it off, or reset or close the game in an emulator.

- If you recorded your journey, it is saved. Choose Continue next time.
- If you did not, your last record is still there, unchanged, and Continue takes you back
  to it.
- An emulator keeps the record in a file that it writes itself, and some only write it
  when you leave the game or open their menu. Do that before you switch the machine off.

Since v0.4.2 the last row of the farewell says "You may now turn off the power."

---

## Known issues this patch does not fix

- **Another hero's scroll can be written over without a question (both games).** When you
  record on a scroll that holds another hero's journey, the game asks "Is it okay to erase
  scroll <name>?" first. But it compares only the first five letters of the two names. If
  those are the same, as in "Marianne" and "Mariana", it takes them for the same hero and
  writes over the scroll without asking. This is the Japanese game's own code, where a
  name has at most four letters; RPGOne's translation allows eight. Every version of this
  patch has it. If two of your heroes' names begin alike, check the scroll before you
  choose it. A fix is planned for v0.4.3.
- **The Sea Cave in Dragon Quest II.** A review reports distorted map graphics in the
  lava areas. I could not reproduce it. In Mesen 2, battles in all three lava rooms
  leave video memory and palettes exactly as the Japanese game does, and every graphics
  transfer finishes during vertical blank, and a full playthrough in a current Snes9x
  showed no graphics problems either. If you see it, please report your emulator and a
  savestate.
- **Untranslated Dragon Quest I ending text.** The romhacking.net entry says the King's
  ending text is untranslated if you rescue the princess but do not bring her back. I
  could not reproduce it. With the princess never rescued, returned, or still carried at
  the end, the King's ending text is in English and follows the Japanese script.
  RPGOne's v1.1 notes list "Missing pointer for rescuing Princess after the defeat of
  Dragonlord fixed", so the report probably describes an older version.
- **The Snes9x freeze after battle** that one review fixed by turning off CPU sound
  emulation. I did not reproduce it in Mesen 2, and a full playthrough of both games
  in a current Snes9x had no freezes.

---

## Which file to use

| You want | Use |
|---|---|
| Japanese-style names (Roto, Laura, Linda) | `dq1-2-fixed-patch-radmageirl-dq.bps` or `.ips` |
| NES-style names (Erdrick, Gwaelin, Cannock) | `dq1-2-fixed-patch-radmageirl-dw.bps` or `.ips` |

The two patches at the top level are for a ROM **without** a copier header. If your
ROM is 1,573,376 bytes it has a 512-byte header: either remove it, or use the matching
patch in `headered/`. The headered patches expect an all-zero header, which is what
romhacking.net lists for RPGOne's patch. The `.ips` works on any header; the `.bps`
checks the whole file, header included, and refuses anything else.

Apply the patch to the **original Japanese ROM**, not to a ROM that already has
RPGOne's patch on it. This patch already contains RPGOne's translation and mziab's fix.

### Hashes

Original Japanese ROM:

| | Size | CRC32 | SHA-1 |
|---|---|---|---|
| headerless | 1,572,864 | `98BB6853` | `1c0c6d78bf2bc29160adf48b17ebf5a5bc46230e` |
| headered (all-zero header) | 1,573,376 | `AA4D4E0A` | `122b599e80a5d1d7999d1936d2cf9f5bf5f257a9` |

Patched ROM:

| | Size | CRC32 | SHA-1 |
|---|---|---|---|
| DQ, headerless | 2,097,152 | `364DFDB0` | `c3c4326e36d910f8efa9b89ddf26f484fecbfcc4` |
| DQ, headered | 2,097,664 | `2B01BD5B` | `7d16cd3900d5b8a1159f79ed5c4f642d95a3eb54` |
| DW, headerless | 2,097,152 | `87E4A43B` | `d0624f9437bb25b523fa3bda5c2122906ae9ffd3` |
| DW, headered | 2,097,664 | `9AA8E4D0` | `5705a2a90c705ca44ce5c21ddf4195937cb91c34` |

Patch files (SHA-1):

| File | SHA-1 |
|---|---|
| `dq1-2-fixed-patch-radmageirl-dq.bps` | `b56eceeb94f43dfc931720404168b18e81fbad88` |
| `dq1-2-fixed-patch-radmageirl-dq.ips` | `07bed20ca45efbf5fa492c66568f58942e9443f7` |
| `dq1-2-fixed-patch-radmageirl-dw.bps` | `2dcf4001b41c0b8f40ea8f25366ae12372b6757d` |
| `dq1-2-fixed-patch-radmageirl-dw.ips` | `ce11d2e77855c0e3a5e1424f5a04abfdd369fc8b` |
| `headered/dq1-2-fixed-patch-radmageirl-dq-headered.bps` | `7f79a92c2c89fed7204317c961e6fb9b7bd6dbe5` |
| `headered/dq1-2-fixed-patch-radmageirl-dq-headered.ips` | `e3ae4f1c9139c263d5035e2fda37052fda7ff545` |
| `headered/dq1-2-fixed-patch-radmageirl-dw-headered.bps` | `aafbc841307982808344148db4b7454bd5a9eb94` |
| `headered/dq1-2-fixed-patch-radmageirl-dw-headered.ips` | `1b7bdaf02000f8e832e006ebd245648a5ed9f292` |

---

## How I checked it

The title screen, the Leaf scene, the Dragonlord's offer, the name swap, the
new-game name bug and the level 30 save were each reproduced on RPGOne v2.0 with
mziab's fix, then checked again on the fixed build, in Mesen 2 running headless with
scripted input. Names were set to the worst case where it matters: 8-letter hero and
prince names for the Leaf scene and the swap, "Samantha" for the new-game name bug.
The Dragonlord's offer was checked inside Dragon Quest I with both answers, using a
test build that opens with that speech. The Princess's Love digit and the King's
speech were checked against the Japanese script, then shown on v2.0 and on the fixed
build through test builds that start each message (the King's speech in both flavors).
(Corrected in v0.4.1: for the King's speech that check compared the branch with the
Japanese script, but not what the line says, so it missed that RPGOne's line is a
mistranslation.) Beyond these targeted tests, I played both games through to the end on a
laptop running a current Snes9x, with no graphics problems and no freezes.

For v0.2, the second prince was reproduced on RPGOne v2.0 and v0.1 from a controlled
save state: story flags set directly, the prince joined at the Leftwyne inn, the King's
script run, then Leftwyne entered again. The Japanese ROM under the same steps shows no
second prince, and neither does the fixed build; the King's speech that sends the
prince to Leftwyne still plays when you are alone. The princess's farewell was run
through a test build that starts that message, on the Japanese ROM, v0.1 and the fixed
build. The Dragon Quest I ending was played from a save state through the ceremony and
the credits on the Japanese ROM and both flavors; the three princess cases were checked
with a test build that starts the King's ending script. The Status menu was checked in
both flavors. For the Sea Cave, battles were
forced in each lava room and video memory, palettes and DMA timing were compared with
the Japanese ROM.

For the 256-byte limit I also scanned the whole script, following every branch. After
the fixes, the only message it finds that crosses byte 255 because of long names is a
second copy of the Dragonlord's speech in bank `$32` that I found no reference to.

For v0.3, the fixes that change what happens in play were reproduced first and checked
again after the change, in Mesen 2 with short scripted runs from save states: real
battles for Chance, the real Charlock throne room for the Dragonlord, the field menu for
spells, a real Search for a hidden item, and test builds that start a single message
where reaching it in play would take hours. The Japanese ROM was run the same way
wherever it has the same scene. Text-only changes were checked by decoding the script,
with a sample of each kind shown in Mesen. Beyond that,
`tools/check_fixes.py` runs 297 static checks without an emulator: each fixed script is
walked as the game runs it and compared with the Japanese one, every changed byte must
belong to exactly one fix, and skipping all v0.3 fixes must rebuild v0.2 byte for byte.
`tools/check_patches.py` applies the eight released patches with its own IPS and BPS
code and compares the results with the build. This is targeted testing, not a new full
playthrough.

For v0.4, the companion names were checked in Mesen 2 by running the new-game routine
with many hero names in both flavors: every one of the eight names for each companion
appears, and each pair matches a separate model of the Japanese rule (DQ) or the NES rule
(DW). For DW, the same hero names were also entered in the NES *Dragon Warrior II*, in
Mesen, and gave the same companions in all 21 cases. The item names were checked in the
field Item list, Status, Equip, the battle item list (in both columns), the shops and the
messages that print them, with the items placed in the inventory directly.
`tools/check_fixes.py` now runs 358 checks, and skipping all v0.4 fixes rebuilds v0.3.0
byte for byte.

For v0.4.1, the King's words on Continue and the old man with the Staff of Rain were
reproduced on v0.4.0 and checked again on the fixed build in Mesen 2 in both flavors,
the King by continuing real saved games and the old man with and without the Silver
Harp. To find lines that run past the window, every conversation in both games was run
in Mesen with test builds that take each branch in turn and log where every letter is
drawn: 279 runs per flavor for Dragon Quest I and 478 for Dragon Quest II, with the hero
named "mmmmmmmm" and, in Dragon Quest II, the Prince and the Princess given the widest
names the game can give them. Shop and item keeper lines were run again with real item
names. Each line found was shown in Mesen before and after the change, and so was every
new or repointed message. Every repointed record was compared with the Japanese game's
record, and the one new line with the Japanese script. `tools/check_fixes.py` now runs
532 checks, including the width and row count of every changed line, and that each
repointed record gets the message the Japanese game gives it; skipping all v0.4.1
fixes rebuilds v0.4.0 byte for byte. A Dragon Quest II game saved on v0.4.0 continues on
v0.4.1 with the same names and data, and so does a Dragon Quest I save.

For v0.4.2, I first compared the code behind the reported freeze: the part that stops the
game is byte for byte the same in the Japanese game, RPGOne v2.0 and every version of this
patch. Then all six farewells were run in Mesen 2 in both flavors, with and without
recording, with the hero named "mmmmmmmm": the new row fits, the game stops at the same
moment as before, ignores the controller, and starts again after a reset. Both answers to
the restored warning and to the two corrected questions were run on the Japanese ROM,
v0.4.1 and v0.4.2, and now lead to the same places as in the Japanese game. A recorded
journey comes back after a reset, and stopping without recording leaves the battery memory
unchanged, to the byte. For the erase question I used a battery file with two different
journeys: Yes writes over the chosen scroll and leaves the other one alone, and No changes
nothing. The new row is stored in bytes that the Chance fix had freed, so I also ran every
outcome of Chance in a battle again, and none of them reads those bytes. The earlier Mesen
tests and the search for lines that run past the window were repeated for v0.4.2.
`tools/check_fixes.py` now runs 624 checks, and skipping all v0.4.2 fixes rebuilds v0.4.1
byte for byte. I have not tested on a real console or on a Wii.

---

## Rebuilding

`tools/build.py` rebuilds both flavors from the three original files:

```
python tools/build.py --jp "Dragon Quest 1 & 2 (J).smc" \
    --rpgone "DQV20%s.IPS" --mziab "dq12fix_%s.bps" --release .
```

It takes your own Japanese ROM (headered or not), RPGOne's v2.0 IPS files and mziab's
BPS files, checks the CRC32 at every stage, applies each fix only after confirming the
bytes it replaces, and writes the patches. Every fix has an id, so `--only` and `--skip`
build a chosen set of fixes. Dependencies between fixes are enforced: a fix that needs
another one, or does not find the bytes it expects, stops the build with an error
instead of writing a patch for an unsupported combination. For example, "You may now turn
off the power." is stored in bytes that the Chance fix frees, so `--skip chance` also
needs `--skip quit_power_off_line`, and the error says so. `tools/check_fixes.py` and
`tools/check_patches.py` take the same inputs and run the checks described above.
`tools/chunkscan.py` is the 256-byte scanner and `tools/txt.py` decodes the script.

---

## Credits

### English translation v2.0 (2003): RPGOne Translations and EvilTeam Traduções

From the credits in their v2.0 readme:

| | |
|---|---|
| Project leader | ChrisRPG |
| English script | SpSpiff |
| Script editing | Arch Demon, Brightman, ChrisRPG |
| ASM programming | Arch Demon, Byuu (credited on romhacking.net as Near), ChrisRPG |
| Graphics | Brightman |
| Savestate tool (DQST) | Cynsob, Zeke_D |
| Testing | Alexander Sirlin, Arch Demon, Brennan Brooks, Brightman, ChrisRPG, Firebrand, Jeremy Gallen, Junts, King Mike, Magnus, Paul Kangas, Squall, Tony, Zeke_D |
| Additional thanks | Anoda, Brightman, Byuu, Dark Force, Emu X Haven, Endwin, Fear Gaia, Gideon Zhi, Pendy, Zeke_D |

Their own credits also appear in the game: on the screen shown at power-on, and in
the Dragon Quest I ending after the original staff.

### Title screen fix v1.0 (2012): mziab

The Dragon Quest I title screen fix, included unchanged.

### Comparison: Rod Mérida's DQ1n2Fix (2021)

Several v0.3 fixes cover bugs that Rod Mérida's DQ1n2Fix patch for the DQ flavor also
fixes; comparing against it and its readme helped find them. Each fix here was made
independently from the Japanese script, and no data from his patch is used.

### Dragon Quest I+II (1993): Enix

The original game. *Dragon Quest* and all related names are trademarks of Square Enix.

### This patch: RadMageIRL

The fixes listed above, the build script and the tools in `tools/`. Testing was done in
[Mesen 2](https://www.mesen.ca/).

---

## License

My own work in this repository is released under the [MIT License](LICENSE): the
build script and tools in `tools/`, the fixes described above, and this documentation.

That license does not cover anyone else's work. The patch files also contain RPGOne
Translations' and EvilTeam Traduções' English translation and mziab's title screen fix,
which remain theirs, and *Dragon Quest I+II* belongs to Square Enix. As RPGOne's readme
asks, do not distribute these patches with a ROM image; please do not distribute
patched ROMs either.
