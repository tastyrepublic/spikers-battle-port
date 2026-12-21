# Spikers Battle fighters in Spikeout

<p align="center">
  <a href="https://buymeacoffee.com/donfy"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black"></a>
</p>

An unofficial fan project that brings the fighters of **Spikers Battle** (SEGA, 2001) into the full co-op adventure
of **Spikeout: Final Edition** (SEGA, 1999).

<p align="center">
  <a href="https://youtu.be/HcVYZ0QkIlg"><img src="images/select-hikaru.jpg" alt="Hikaru on Spikeout's new select screen" width="720"></a>
  <br><sub><b>New:</b> Hikaru and Fengli with their own place in the game. <a href="https://youtu.be/HcVYZ0QkIlg">▶ Watch the video on YouTube</a></sub>
</p>

> **No ROMs or game files here, and there never will be.** The new version is made by a tool, the ROM builder: you
> give it your own copies of both games, and it builds the new ROM from them on your computer.

**Videos:** [Hikaru and Fengli: the new screens](https://youtu.be/HcVYZ0QkIlg) · [Fengli in Spikeout](https://youtu.be/6nyIsTPQw88) ·
[Hikaru in Spikeout](https://youtu.be/8KqTD6FvvWc)

## The ROM builder (coming soon)

![The ROM builder](images/builder.jpg)

A small program that makes the new ROM from your own sets:

- **You give it:** Spikeout: Final Edition (`spikeofe.zip`), Spikers Battle (`spkrbtl.zip`) and Spikers Battle's disc
  image (`gds-0005.chd`), with the names MAME uses. It finds the disc by itself when it sits beside `spkrbtl.zip`.
- **It checks them first**, and tells you plainly when a file is the wrong one or damaged.
- **It makes** `spikeoutx.zip` and the entry Supermodel 3 needs in its `Games.xml`. Your own files are never changed.
- **It holds nothing from either game.** Everything in the new ROM comes from the sets you give it.

The new ROM runs in **Supermodel 3**. Support in the [Spikeout recompilation](https://github.com/tastyrepublic/spikeout-recomp)
comes next.

## What the new ROM has

**Two new fighters, added and not swapped in.** Hikaru and Fengli join the four original fighters, who all stay. They
fight with their own moves, throws and voices from Spikers Battle.

**A new select screen**, with room for all of Spikers Battle's fighters. The ones still being ported say *COMING SOON*.

| | |
|---|---|
| ![Hikaru on the select screen](images/select-hikaru.jpg) | ![Fengli on the select screen](images/select-fengli.jpg) |

**A new continue screen.** When you continue, you can switch to any fighter, the new ones too, and each new fighter
shouts as you pick them.

![The continue screen with Hikaru and Fengli](images/continue.jpg)

**Linked play, 2 to 4 cabinets.** The new fighters appear on the *THE NEW TEAM* screens when a player joins, and play
alongside everyone else.

| | |
|---|---|
| ![Linked play, two cabinets](images/link-two.jpg) | ![Linked play, four cabinets](images/link-four.jpg) |

**Their faces on the map** between stages, and a **second colour** for each new fighter, as the original fighters have.

| | |
|---|---|
| ![New faces on the map](images/map-faces.jpg) | ![Fengli's second colour](images/colour-fengli.jpg) |

![Hikaru's second colour](images/colour-hikaru.jpg)

## Where it is now

- **Hikaru and Fengli are done**: moves, throws, voices, the select and continue screens, the map, linked play.
- **All 15 fighters' models** are in, including the 7 hidden ones, with their swinging hair and clothes. The other 13
  don't have their own moves in Spikeout yet.
- **Now:** the ROM builder. **Then:** more fighters.

![Hikaru on the docks, with a name and portrait on the game's own display](images/docks.jpg)

| | |
|---|---|
| ![Running lariat](images/lariat.jpg)<br>Running lariat | ![Punch combo](images/combo.jpg)<br>Punch combo |
| ![Charged punch](images/charge.jpg)<br>Charged punch | ![Special attack](images/special.jpg)<br>Special attack |
| ![Sweep](images/sweep.jpg)<br>Sweep | ![Special throw](images/throw.jpg)<br>Special throw |

## The fighters

Each pair is the same pose: Spikers Battle on the left, the same fighter standing in Spikeout on the right.

![All 15 fighters, Spikers Battle beside Spikeout](images/fighters.jpg)

Spike, White, Linda and Tenshin were already in Spikeout; these are their Spikers Battle versions. Hikaru, Fengli,
Gorn and Alberto were new, and Bullet, Shenlong, Rudolf, Raphael, Kitty, Clay and Champ are hidden in the game.

## What changed between the two games

The two games look close, and much of Spikers Battle's art is Spikeout's. But the characters were reworked:

**Hands.** Spikeout's fingers are one solid block, like a mitten. Spikers Battle gives every finger its own shape,
with nearly twice the triangles (White's hand: 88, then 166).

![White's hand in both games](images/hands.jpg)

**Swinging parts.** Spikers Battle moves hair, braids, sashes, coat tails and fringes with their own physics: Hikaru's
two braids, Shenlong's waist cloth, Raphael's coat tails. Here is Tenshin from behind: Spikeout only has the knot;
Spikers Battle adds the bow and two tails that swing as Tenshin moves. Both pictures are from inside Spikeout.

![Tenshin's back in both games](images/tenshin-back.jpg)

**Sharper textures.** Many are the same paintings at a higher resolution. The tattoo on Tenshin's back has twice the
pixels.

**Joints.** Spikeout covers the elbows, knees and hips with extra skin pieces rebuilt every frame. Spikers Battle has
none: it joins the body parts to each other instead.

**A little more detail overall.** White went from 1,521 to 1,785 triangles.

One thing did *not* change: the back of Tenshin's waist is painted with the tattoo mirrored, so a stray bit of leaf
shows up on the wrong side. The slip is in both games; the tails hide it in Spikers Battle.

Close up, from left to right: the real Spikers Battle, our port, and Spikeout. The stray leaf is at the bottom of the
last one, just above the belt.

![Tenshin's lower back in Spikers Battle, the port and Spikeout](images/tenshin-waist.jpg)

## Why wasn't Spikers Battle a full Spikeout?

Spikeout sends up to four players through a city, stage after stage. Spikers Battle kept the characters and the
fighting, but made it a battle between players in closed arenas.

We have found **no statement from the developers** about why. It was designed as a versus game, so it isn't clear that
a full adventure was ever planned. Our guess is that it comes down to the time: by 2001 arcades were shrinking, SEGA
was leaving the console business, and a versus game needs a few arenas and not a whole city of stages, enemies and
bosses. Players at the time missed the adventure, and the game left many arcades quickly
([Japanese Wikipedia](https://ja.wikipedia.org/wiki/%E3%82%B9%E3%83%91%E3%82%A4%E3%82%AF%E3%82%A2%E3%82%A6%E3%83%88)).
We know of no home version, so its new fighters have been hard to see ever since.

## What if it finally came true?

That is this project. Hikaru breaking through the docks. Shenlong, Rudolf and Raphael against Spikeout's bosses. Up to
four players, each with a fighter who never had a story to play, in the whole game from the first stage to the last.

The new ROM runs in Supermodel 3 now. Next it will run in the [Spikeout recompilation](https://github.com/tastyrepublic/spikeout-recomp),
with its online play. Real hardware is a goal, not a promise: it hasn't been tried yet.

## Support the project

Porting a fighter is slow, spare-time work, and there are 13 still to go. **Monthly support is what helps most**,
because it lets the work carry on from one fighter to the next.

<p align="center">
  <a href="https://buymeacoffee.com/donfy"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-donfy-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>
</p>

Enter any amount and tick **Make this monthly**. A one-time coffee is welcome too.

## Legal

Not affiliated with or endorsed by SEGA. Spikeout and Spikers Battle, their characters and their artwork belong to
SEGA. The pictures here show work in progress. Please don't ask for ROMs.
