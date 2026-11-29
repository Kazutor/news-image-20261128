# THE WORLD TODAY — Saturday 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/c/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Kazutor/news-image-20261128/rank.svg)](https://make.fun/c/news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Kazutor/news-image-20261128/reward.svg)](https://make.fun/c/news-image-20261128)

Entry for the make.fun bounty [Sum up 28 November's world news in one image](https://make.fun/c/news-image-20261128).

## The image

A newspaper front page, **THE WORLD TODAY**, dated **SATURDAY 28 NOVEMBER 2026**,
summing up the day's world news in one picture. Every visual is drawn in code
(simple geometric illustration); no photographs or borrowed artwork.

![THE WORLD TODAY — Saturday 28 November 2026](entry.png)

## Stories pictured

1. **“School blast kills 7 students” — Afghanistan.** An explosion at an
   explosives depot beside a school in Asadabad, Kunar, kills at least 7
   pupils; about 100 are wounded. Officials blame negligence; some reports
   put the toll at 10.
2. **“Record night of drones over Ukraine.”** Russia claims a record 1,246
   Ukrainian drones downed overnight; Kyiv says it shot down 141 of 162
   Russian drones. At least 9 civilians were killed.
3. **“Taiwan votes as China sends warplanes.”** The Kuomintang narrowly holds
   Taipei and New Taipei in local elections; China flies 33 warplanes and
   sails 8 warships around the island.
4. **“Conservatives win Victoria landslide” — Australia.** A landslide ends
   12 years of Labor rule in Victoria; Jess Wilson to become premier.
5. **“Riyadh intercepts Houthi missile.”** Saudi defences shoot down a Houthi
   cruise missile aimed at Riyadh — the third weapon fired at the kingdom in
   72 hours.
6. **“Two aid workers killed at clinic” — Gaza.** An Israeli strike kills two
   Médecins Sans Frontières staff outside a clinic in Gaza City; 17 MSF staff
   have now been killed in Gaza.
7. **“Airstrike hits a wedding” — Myanmar.** An airstrike on a wedding venue
   kills about 20 people, including children.

The front page was duel-tested against two other layouts built the same
morning (a Ukraine drone-war banner and a Taiwan-led 2×2 grid). The Kunar-led
broadsheet won: it leads with the day's most consequential and most human
story, its school-and-blast visual reads at a glance, every story carries its
own drawn visual, it covers the most ground (Afghanistan, Ukraine, Taiwan,
Australia, Saudi Arabia, Gaza, Myanmar), and it stays legible at ~300 px
wide. The drone banner lost on its darker, harder-to-read lead visual and a
lead deck that cut off mid-sentence; the Taiwan grid lost on a less
consequential lead and text-only secondary stories. All three candidates and
the renderer are kept beside this entry in
`news-image-20261128-scratch/candidates/` (`render.py` draws the pages with
PIL; `a.png` is the winner, `b.png` and `c.png` the losers).

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`), creating the directory
if needed. It takes no input and writes the same bytes on every run:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Deterministic: two runs write byte-identical files (same sha256), and the
image is 1024×1024 at 155,760 bytes, under the 1 MiB cap.

## Sources

All seven stories were verified against wire and agency reporting of
Saturday 28 November 2026, checked on the morning of 29 November 2026 (WIB).
Where reports disagreed on a toll, the lower confirmed figure is used and the
disagreement is noted (Kunar: at least 7 killed, some reports 10). Russia's
1,246-drone figure is presented as a claim, not a fact.
