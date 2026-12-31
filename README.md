<h1 align="center">Two new fighters just walked into Spikeout</h1>

<p align="center"><b>Hikaru and Fengli from Spikers Battle (SEGA, 2001), playable in the co-op adventure of
Spikeout: Final Edition (SEGA, 1999). Build the new ROM yourself, from your own copies of both games.</b></p>

<p align="center">
  <a href="https://github.com/tastyrepublic/spikers-battle-port/releases/latest"><img alt="Download the ROM builder for Windows" src="https://img.shields.io/badge/Download-ROM%20Builder%20for%20Windows-ff5a14?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="images/fights.webp" alt="Hikaru and Fengli fighting in the car park, the mall, the street, an alley, the opera house and the food court" width="720">
  <br><sub>Car park, mall, street, alley, opera house, food court: recorded in Supermodel 3 with a ROM made by the builder</sub>
</p>

<p align="center">
  <a href="#build-it-in-three-steps">Build it</a> ·
  <a href="#whats-in-the-new-rom">What's new</a> ·
  <a href="#testers-wanted">Testers wanted</a> ·
  <a href="#all-15-fighters">All 15 fighters</a> ·
  <a href="#what-changed-between-the-two-games">The two games compared</a> ·
  <a href="https://buymeacoffee.com/donfy">Buy me a coffee</a>
</p>

> [!IMPORTANT]
> **No ROMs or game files here, and there never will be.** The builder holds nothing from either game: everything in the
> new ROM comes from the files you give it. This is an unofficial fan project, not made or endorsed by SEGA.

SEGA gave Spikers Battle new fighters, then kept them in closed arenas, with no city to fight through and no home version
that we know of. Twenty-five years later, they finally get the adventure.

<p align="center">
  <a href="https://youtu.be/0-fs3JSdbng"><img src="images/video-builder.jpg" alt="Watch the ROM builder video on YouTube" width="560"></a>
  <br><sub><a href="https://youtu.be/0-fs3JSdbng">▶ <b>Watch the video</b></a>: how the builder works, and the new ROM in play (1:11)</sub>
</p>

**More videos:** [the new screens](https://youtu.be/HcVYZ0QkIlg) · [Fengli in Spikeout](https://youtu.be/6nyIsTPQw88) ·
[Hikaru in Spikeout](https://youtu.be/8KqTD6FvvWc)

## Build it in three steps

![The ROM builder](images/builder.jpg)

**1. Choose your game files.** The builder checks each one, and tells you plainly if it's the wrong one or damaged.

| You need | What it is |
|---|---|
| `spikeofe.zip` | Spikeout: Final Edition |
| `spkrbtl.zip` | Spikers Battle |
| `gds-0005.chd` | Spikers Battle's disc, found by itself when it's in its usual place |

**2. Press BUILD THE ROM.** It usually takes less than a minute, and your own files are never changed.

**3. Add it to Supermodel 3.** Put `spikeoutx.zip` in the ROMs folder, beside `spikeofe.zip` (it needs both: the new file
holds only what changed). Then copy the new entry into Supermodel's `Games.xml`; `README.txt` in the download shows how.

> [!WARNING]
> **Don't replace Supermodel's own `Games.xml`** with the builder's: your other games would disappear from its list.

The builder and its guide are in English, Traditional Chinese (繁體中文) and Japanese (日本語). It needs 64-bit Windows 10 or
later and a graphics card with Vulkan. Windows may warn about an unknown program, because it isn't signed: *More info >
Run anyway*.

**[Download the ROM builder](https://github.com/tastyrepublic/spikers-battle-port/releases/latest)**

## What's in the new ROM

**Two fighters added, nobody replaced.** Spike, White, Linda and Tenshin all stay. Hikaru and Fengli bring their own
moves, throws and voices from Spikers Battle, and take them through Spikeout's stages:

| Hikaru | Fengli |
|---|---|
| ![Hikaru in the car park](images/stage-carpark.jpg) | ![Fengli's charged attack in the mall](images/stage-mall.jpg) |
| ![Hikaru knocking down a street crowd](images/stage-street.jpg) | ![Fengli's charged attack in the alley](images/stage-alley.jpg) |
| ![Hikaru in the opera house](images/stage-opera.jpg) | ![Fengli in the food court, a chair about to fly](images/stage-foodcourt.jpg) |

**A new select screen,** with room for all of Spikers Battle's fighters. The next
ones to be ported say *COMING SOON*.

| | |
|---|---|
| ![Hikaru on the select screen](images/select-hikaru.jpg) | ![Fengli on the select screen](images/select-fengli.jpg) |

**Down, but not out.** The new continue screen lets you come back as someone else, and Hikaru and Fengli shout as you
pick them.

![The continue screen with Hikaru and Fengli](images/continue.jpg)

**Bring your team.** On linked cabinets, 2 to 4 of them, the new fighters appear on the *THE NEW TEAM* screens when a
player joins.

| | |
|---|---|
| ![Linked play, two cabinets](images/link-two.jpg) | ![Linked play, four cabinets](images/link-four.jpg) |

**The small things too:** their faces on the map between stages, their names and portraits in the fight, and a second
colour each, as the original fighters have.

| | |
|---|---|
| ![New faces on the map](images/map-faces.jpg) | ![Fengli's second colour](images/colour-fengli.jpg) |

![Hikaru's second colour](images/colour-hikaru.jpg)

## Testers wanted

This is the first test version, so you may be the first person to try something. We'd most like to know about:

- **A long run** with Hikaru or Fengli: how far did you get, and did anything look or sound wrong?
- **The original four**: does anything play differently from before?
- **Linked cabinets**, which haven't been tested yet with ROMs made by the builder
- **Your PC**: did the builder start, and did it build?

**[Tell us what you found](https://github.com/tastyrepublic/spikers-battle-port/issues)**: what you did, what you saw, your
Windows version and graphics card, and a picture if you can. Please never post game files.

**Known limits:** Windows only for now. The announcer doesn't call the new fighters' names. The new ROM runs in
Supermodel 3; [Spikeout Recomp](https://github.com/tastyrepublic/spikeout-recomp) can't run it yet.

## Where it goes next

- [x] **Hikaru**
- [x] **Fengli**
- [x] **The ROM builder**, first test version for Windows
- [ ] The new ROM in [Spikeout Recomp](https://github.com/tastyrepublic/spikeout-recomp), with its online play
- [ ] The other 13 fighters. Their models already stand in Spikeout, with their swinging hair and clothes; their moves
  come next
- [ ] Real hardware: a goal, not a promise. It hasn't been tried yet

## All 15 fighters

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

**Two of the fifteen are in. Thirteen to go.**

![Hikaru on the docks](images/docks.jpg)

| | |
|---|---|
| ![Running lariat](images/lariat.jpg)<br>Running lariat | ![Punch combo](images/combo.jpg)<br>Punch combo |
| ![Charged punch](images/charge.jpg)<br>Charged punch | ![Special attack](images/special.jpg)<br>Special attack |
| ![Sweep](images/sweep.jpg)<br>Sweep | ![Special throw](images/throw.jpg)<br>Special throw |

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
