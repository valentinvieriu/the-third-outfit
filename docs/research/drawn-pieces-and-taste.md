---
title: Drawn Pieces and Learned Taste
description: Research on drawing a piece from its fields with code, and on learning a person's taste from the choices they make, with what to try first.
---

# Drawn pieces and learned taste

_Checked 6 December 2026 · Exploratory research · Companion to [Imagined capsules](./imagined-capsules.md)_

[Imagined capsules](./imagined-capsules.md) asks whether a capsule can be designed from a brief. Two practical questions follow. Could we draw a shirt from its category, colour and other details, without a photo or an image model? Could we learn what someone likes by showing them choices instead of asking them to describe their style?

## Findings at a glance

- **A drawing made by code is worth trying whatever else happens.** A piece without a photo shows a square of colour today. A plain drawing from the same fields would say more, and it needs no model.
- **Research on parametric garments aims at sewing.** GarmentCode builds sewing patterns from parts with named parameters. A flat drawing needs far less, and can borrow the idea without the machinery.
- **Learning from choices is an established method, for sliders.** Sequential Gallery finds a person's preferred photo settings by showing a grid and asking for the best one. It assumes every parameter is a continuous number.
- **A capsule is mostly lists.** Category, colour, season and occasion are fixed lists, and the pieces depend on each other. The method does not carry over as it stands.
- **It needs a generator first.** Something must turn a few dials into a whole capsule. Whether a model can do that is what the [first experiment](./imagined-capsules.md#_11-a-first-experiment) tests.
- **Plain counts come before any model.** Show two designs that differ in one thing, let the person pick, and count the picks.
- **A drawing leaves out cloth and fit.** What a person likes in a drawing is mostly colour, contrast and proportion. It has to be asked again when the picture gets closer to the garment.
- **A hidden taste score would be new for this site.** The Canvas reports gaps and counts, never a score. A model that ranks designs for a person is one, even when it is not shown.

This is a review, not a decision. Every link was opened on 6 December 2026, and [Claims that did not hold](#claims-that-did-not-hold) lists what an earlier discussion got wrong. No code on this page was run. Nothing here changes the Canvas.

## 1. Three ways to show a piece

| Shown as  | Made by                    | A change costs       | It shows                                 | It leaves out                            |
| --------- | -------------------------- | -------------------- | ---------------------------------------- | ---------------------------------------- |
| Fields    | The person, or a design    | Nothing              | Name, category, colour, a line of detail | What the piece looks like                |
| A drawing | Code, from the fields      | Nothing: it redraws  | Shape, colour, length, a few details     | Cloth, drape, fit                        |
| A picture | A camera or an image model | A new photo or a run | Cloth, texture, how the light falls      | Little, but it can drift from the fields |

The fields stay the source. A drawing and a picture are both made from them, so a change to the Grey trousers is made once and shows in every outfit.

The Canvas has the first and the third today. A piece shows its photo, and a piece without one shows its swatch (`ui/piece-thumb.vue`). The Everyday capsule's [16 images](./sources.md#everyday-capsule-images) are generated pictures.

## 2. Drawing a piece from its fields

What the fields could drive now:

| Field            | In the drawing                                    |
| ---------------- | ------------------------------------------------- |
| Subcategory      | The shape: a shirt, a pair of trousers, a loafer  |
| Colour or swatch | The fill                                          |
| Description      | Nothing. It is free text, and code cannot read it |

Eight shapes would draw the whole Everyday capsule: Shirt, T-shirt, Trousers, Chinos, Jacket, Sneakers, Loafers and Watch. The taxonomy has 46 subcategories in all.

The free text is where the drawing runs out. The Beige camp-collar shirt is a Shirt like the Navy oxford shirt, and only its description says "Linen, short sleeves, open collar, straight hem." To draw the two differently, sleeve length and collar would have to be fields. This is the same gap that [Imagined capsules](./imagined-capsules.md#a-piece-that-is-only-a-description) found for comparing pieces: cloth, pattern and cut need short fixed lists.

Two projects show how others describe a garment as data:

| Work                                                                                                                                                                           | What it does                                                                                                                                                     | What to take                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [GarmentCode](https://igl.ethz.ch/projects/garmentcode/) (Korosteleva and Sorkine-Hornung; SIGGRAPH Asia 2023) · [code](https://github.com/maria-korosteleva/GarmentCode), MIT | "the first DSL for garment modeling". A garment is a program built from reusable parts, with design parameters and body measurements. It outputs sewing patterns | The idea: a garment as parts with named parameters and presets. The patterns and the body model are far more than we need |
| [Siluetra](https://github.com/Leesdro/Siluetra), MIT for its own code. New in October 2026, one star                                                                           | An editor for flat sketches in SVG: "Create garment silhouettes, panels, seams, zippers, pockets". It says of itself: "It is not pattern-making software"        | The list of what a flat sketch is made of. It is a drawing tool for a person, with no parameters that code could set      |
| [Zalando's 2018 paper](./imagined-capsules.md#_2-research-that-generates-garments), already in the library                                                                     | One generated image whose colour, texture and shape are set separately                                                                                           | The same split of a garment into a few named dials, done with a trained model                                             |

### A small trial

1. Draw four shapes as SVG in one Vue component: a shirt, trousers, a shoe and a jacket.
2. Give each three parameters: the fill, one length (sleeve or leg) and one width (slim, regular, relaxed).
3. Use the drawing where a piece has no photo, in place of the swatch, and lay the Everyday capsule out with `<CapsuleSheet>`.

What to read from it:

| Question                                              | Why it matters                                                        |
| ----------------------------------------------------- | --------------------------------------------------------------------- |
| Can the five saved outfits be told apart as drawings? | If not, a drawing adds little to a swatch                             |
| Which details are missed first?                       | They name the fields to add: sleeve, collar, leg, pattern             |
| Does the capsule read as one wardrobe?                | A sheet of drawings should show the palette and the reuse at a glance |
| How many shapes before it is useful?                  | Eight cover the example. A real wardrobe may need most of the 46      |

The trial needs no model, changes no rule, and is useful to the Canvas even if nothing else on this page is built.

## 3. Learning taste from choices

The idea rests on one claim: a person can pick the design they prefer more easily than they can describe their taste. It is a fair starting point, and nothing on this page tests it.

| Work                                                                                                                                                                                                                                                                                             | What it does                                                                                                                                                                         | Evidence and reuse                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Sequential Gallery](https://koyama.xyz/project/sequential_gallery/) (Koyama, Sato and Goto; SIGGRAPH 2020) · [paper](https://arxiv.org/abs/2005.04107), read in the [ar5iv copy](https://ar5iv.labs.arxiv.org/html/2005.04107) · [code](https://github.com/yuki-koyama/sequential-gallery), MIT | Shows a grid of variations. The person clicks the best one, the grid zooms in, and Bayesian optimisation chooses the next grid. Each grid is a two-dimensional slice of all settings | Photo enhancement with 12 settings on a 5 by 5 grid. Six participants, about five rounds each on average, in a study the authors call preliminary. C++ with Python bindings |
| [BO as Assistant](https://koyama.xyz/project/bo-as-assistant/) (Koyama and Goto; UIST 2022) · library: [sequential-line-search](https://github.com/yuki-koyama/sequential-line-search), MIT                                                                                                      | Watches the person move sliders, estimates what they are after, and offers suggestions at the side that they can take or ignore                                                      | Shown on photo colour, 3D shapes and procedural materials. The person keeps the lead, which is the closer fit to "the person decides"                                       |
| [BoTorch: pairwise comparison data](https://botorch.org/docs/v0.13.0/tutorials/preference_bo)                                                                                                                                                                                                    | A tutorial that learns a preference from "this one over that one" answers alone, with its `PairwiseGP` model                                                                         | A toy problem with four continuous dimensions. A maintained Python library, not a browser one                                                                               |

The authors' [five-minute demonstration](https://www.youtube.com/watch?v=PmvS1ywENWA) of Sequential Gallery is the quickest way to see the interface. Its title and channel were checked; it was not watched for this page.

What does not carry over to a capsule:

- **The settings must be continuous numbers.** The paper assumes they all are, and names discrete choices such as layouts and fonts as out of reach. A piece is mostly choices from lists.
- **The number of settings must stay small.** The paper says the method does poorly beyond about 20. Fourteen pieces with several fields each are well past that.
- **Something must turn settings into a design.** In the paper a setting is a slider on a photo filter. Here it would be a dial such as "more tailored", and a model would have to turn dials into a whole capsule, the same way every time.
- **Taste is assumed to stand still.** The method takes the person's preference as fixed. The point of looking at many capsules is partly that taste moves.
- **One person gives few answers.** A few dozen picks will not support a model with many dials.

The third point is the one to settle first. The [first experiment](./imagined-capsules.md#_11-a-first-experiment) asks whether three directions give three different lists of pieces, and whether one brief gives the same design twice. If they do not, there is no space to search.

### The plain version

Before any model, the same idea works with counting:

1. Make two designs that differ in one thing: the palette, how tailored the pieces are, or how many colours there are. Hold the rest.
2. Show them side by side as drawings. The person picks one, or neither.
3. Count the picks by what differed, and show the counts: "darker palette: 7 of 9".

A count is a fact about what the person chose, in the Canvas's own manner. It can be read, questioned and thrown away. If the counts are stable, a model may be worth it. If they wander, the person has learned that too.

## 4. Rules for choosing, whatever does the learning

These came out of the discussion and hold for the plain version as well.

- **Sound and liked are two questions.** Code can say whether a design covers its occasions and shares its pieces. Only the person can say whether they like it. A capsule someone dislikes is not a bad capsule.
- **Ask about parts.** Liking a capsule is not liking every piece in it. The person should be able to keep some pieces and turn down others.
- **A change keeps what was kept.** A request such as "more relaxed" should leave the kept pieces alone. Code then lists which outfits the change removed.
- **Ask again when the picture gets closer.** A design liked as a drawing may be disliked as a picture, and again as cloth. Each step up is a new question.
- **Keep showing what is outside the pattern.** If every pair comes from what the person already chose, the choosing only confirms itself.

## 5. What it would ask of our rules

| Rule today                                       | Drawing a piece                 | Counting picks                                       | A learned model of taste                                |
| ------------------------------------------------ | ------------------------------- | ---------------------------------------------------- | ------------------------------------------------------- |
| The person decides; AI never writes to the board | Holds. Code draws, nothing more | Holds                                                | Holds, if it only chooses what to show                  |
| Never a tick or a score; counts are plain facts  | Holds                           | Holds. The counts are shown as they are              | Strained. A ranking of designs is a score, shown or not |
| Data lives in the browser                        | Holds                           | New data: the picks would need a place               | New data: the picks and whatever is learned from them   |
| The app works fully without a model              | Holds                           | Holds when the designs compared are the person's own | Does not hold: it needs a generator of designs          |

The first two columns fit the Canvas as it is. The third needs a decision, and it should wait for the plain version's result.

## 6. Bayesian networks

A different technique with a similar name. A Bayesian network holds a set of linked probabilities and works backwards from what is seen to what is likely behind it.

[Bayesian Network Builder](https://github.com/SAP-archive/bayesian-network-builder) is a small Scala language for writing such networks (Apache-2.0; the repository is archived and read-only). Its author, Giancarlo Frison of SAP, [introduced it](https://community.sap.com/t5/open-source-blog-posts/bayesian-network-builder-is-now-open-source/ba-p/13464632) on 9 September 2020 as "a utility I made when I implemented Zefiro – the autonomous driver of purchase journeys". His example estimates who is buying from what they bought.

For a capsule, the matching use would be to infer what a person needs from a few answers about their week. It is set aside for now, for two reasons:

- **A network needs its probabilities.** They come from data or from an expert. There is no data here, and numbers written by hand would be our opinions with decimals.
- **The brief already asks.** [Four sentences](../learn/your-life.md#write-the-brief) in the person's own words do the same job in the open.

It could become useful once there are records of what was worn, which is the Plan section's ground and not this page's.

## 7. In what order

1. **The drawing trial** in section 2. It stands alone.
2. **The first experiment** in [Imagined capsules](./imagined-capsules.md#_11-a-first-experiment). It says whether a direction is a dial a model can turn.
3. **Paired choices with counts**, from section 3, on the drawings and the designs the first two steps produce.
4. **Bayesian optimisation**, only if the counts are stable and there are more dials than a person can compare by hand.

## Claims that did not hold

- **"Replace their design alternatives with capsule variations."** Sequential Gallery assumes continuous settings and names discrete choices as a limit. A capsule is mostly discrete.
- **"GarmentCode gives us parametric garment drawings."** It gives sewing patterns fitted to body measurements. The idea carries; the code is for another job.
- **"FashionDraw offers editable SVG garments."** It is a paid generation service priced in credits, with SVG as an export. It is not linked.
- **"An interactive garment design study (2022) shows the feedback loop."** Its page refused scripted access on the day, so it is not linked and nothing is claimed for it.
- **"Zephyro."** The project is spelled Zefiro, and its one checked description is the sentence quoted in section 6.
