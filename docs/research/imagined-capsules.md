---
title: Imagined Capsules
description: Research on designing a capsule from a brief when no clothes are given, covering generative fashion research, products, a human method, and what it would ask of the Canvas.
---

# Imagined capsules

_Checked 5 December 2026; human methods and the experiment's design added 6 December · Exploratory research · Companion to [Automated capsules and fashion compatibility](./fashion-compatibility.md), [Fashion datasets](./fashion-datasets.md) and [Drawn pieces and learned taste](./drawn-pieces-and-taste.md)_

Most wardrobe tools start with a list of clothes. But what if you start with a description of your week, the weather and your style, without any pieces to choose from? This review explores how people and software could design a capsule from that brief. It is research, not something the Canvas currently does.

## Findings at a glance

- **Almost everything selects.** The Canvas, Sardrobe, Runway and both capsule papers start from a pool of garments and choose from it. None can return a piece that is not in the pool.
- **Research does generate garments, but as pictures for one outfit.** DiFashion and DualFashion draw new garment images that go together. Neither keeps one garment across several outfits, which is what makes a capsule.
- **Products that imagine a capsule end in a shopping link.** The two consumer tools found both build a capsule from a quiz, and both earn from Amazon links.
- **Human methods exist, and they start in different places.** A painting, a template of four groups, one piece at a time, a hero piece, the person's week. Nearly all of them grow a wardrobe in small groups and stop to look at the outfits.
- **We have imagined one capsule already.** The Everyday capsule was invented from a brief, and its 16 images were generated.
- **A useful experiment is to ask for three outfits per core piece.** That makes the generator reuse pieces instead of designing separate looks. It is an experimental constraint, not a universal rule for wardrobes.
- **Nothing can say an imagined capsule works.** Code can check structure. Fit, cloth and whether it gets worn stay with the person.
- **A first experiment needs no trained model.** A language model, plain code and one generated sheet of images are enough to learn whether the idea is worth more.

This is a review of what exists, not a decision. Every link was opened on 5 December 2026, the ones behind [Where people start](#where-people-start) on 6 December, and [Claims that did not hold](#claims-that-did-not-hold) lists what earlier summaries got wrong. No model or app on this page was run. The Canvas does not invent pieces, and nothing here changes that.

## Three starting points

| Starting point  | Given                         | Question                                          | Where it stops                               |
| --------------- | ----------------------------- | ------------------------------------------------- | -------------------------------------------- |
| Wardrobe first  | The clothes one person owns   | Which of my clothes go together?                  | It cannot see a piece the person lacks       |
| Catalogue first | A shop's or a dataset's items | Which existing items go with this one?            | It can only return what the catalogue holds  |
| Brief first     | A week, a climate, a palette  | Which pieces should exist, and how are they worn? | Nothing confirms the answer against real use |

The Canvas and Sardrobe are wardrobe first. Runway and most compatibility research are catalogue first. This page is about the third row.

## 1. What selects

Two neighbouring projects were read as code, in local copies: Sardrobe at commit `ae283fd` and Runway at `f623871`.

| Project                                                                                                                                       | The pool                                                        | How it is held to the pool                                                                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The Canvas                                                                                                                                    | The person's wardrobe                                           | The model is told "Use only pieces from the catalogue, and name each one by its key." Code drops any key that does not exist                                                                                                   |
| [Sardrobe](./sources.md#sardrobe)                                                                                                             | The person's wardrobe                                           | The prompt says "using only the wardrobe catalog below". A reference photo is "styling inspiration" only: "Select actual pieces from the catalog." Code then fills missing roles from the wardrobe                             |
| [Runway](https://github.com/NeilP211/runway) (no licence)                                                                                     | Polyvore products: a "72k-item catalog", 152,785 items embedded | Choose a seed item and the service returns the nearest compatible items in each category from a vector index                                                                                                                   |
| [Hsiao and Grauman](./fashion-compatibility.md#_1-research-that-selects-a-whole-capsule) (CVPR 2018)                                          | 150 candidates for each layer                                   | Picks four per layer                                                                                                                                                                                                           |
| [Dong et al.](https://hit.globalimpact.cn/en/publications/personalized-capsule-wardrobe-creation-with-garment-and-user-mode/) (ACM MM 2019)   | A shopper's past purchases, taken as their wardrobe             | PCW-DC adds and deletes garments from the "original wardrobe", weighing compatibility with "user preferences, body shapes and consumption habits". Its bodyFashion data holds 11,784 users, 75,695 items and 116,532 purchases |
| [Text2Outfit](https://www.amazon.science/publications/text2outfit-controllable-outfit-generation-with-multimodal-language-models) (ICCV 2025) | Polyvore products                                               | A language model plans the outfit from text, then "retrieves items that match the prompt and are stylistically compatible"                                                                                                     |

Dong et al. was read through its publication record and search excerpts of the [authors' PDF](https://liqiangnie.github.io/paper/PersonalizedCapsuleWardrobeCreationwithGarmentandUserModeling.pdf), not page by page; where the added garments come from was not established. It is the second capsule paper after Hsiao and Grauman, and it models the wearer as well as the clothes.

Text2Outfit is worth a second look for one idea. It splits the plan (which kinds of piece make the outfit) from the lookup (which product fills each kind). A brief-first design needs the first half and can leave the second out.

## 2. Research that generates garments

| Work                                                                                                                                                                                                                                     | What it makes                                                                                                                                                                   | Evidence and reuse                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [DiFashion](https://arxiv.org/abs/2402.17279) (Xu, Wang, Feng, Ma, Zhang and He; SIGIR 2024) · [code](https://github.com/YiyanXu/DiFashion)                                                                                              | Defines Generative Outfit Recommendation: "generate a set of fashion images and compose them into a visually compatible outfit". A diffusion model draws the images in parallel | Tested on iFashion and Polyvore-U, on filling a blank and on whole outfits, with a human evaluation. The repository links a trained checkpoint and shows no licence |
| [DualFashion](https://arxiv.org/abs/2605.17357) (Yu, Wu, Sun and Ma; accepted by SIGIR 2026) · [code](https://github.com/LinkMingzhe/DualFashion)                                                                                        | A garment as a picture and a description together: one branch draws the image, the other writes the text, both steered by structured attribute captions                         | Same two datasets and tasks. Its abstract gives no numbers. The repository trains in three stages, the last on captions rewritten by Gemini, and shows no licence   |
| [Disentangling Multiple Conditional Inputs in GANs](https://arxiv.org/abs/1806.07819) (Yildirim, Seward and Bergmann; KDD 2018 workshop) · [Zalando Research](https://research.zalando.com/project/generative_design/generative_design/) | One garment image whose colour, texture and shape are set separately: "we tune one input at a time"                                                                             | Five pages, from 2018. No code is linked. An early sign that a garment can be drawn from named attributes                                                           |

A fourth paper, OutfitGAN (a CVPR 2022 workshop paper), is said to draw a new item to complete a partial outfit. Its pages refused scripted access on the day, so it is not linked and nothing is claimed for it.

What these do not give a capsule:

- **A garment that lasts.** Each run draws the pieces of one outfit. Nothing carries the same trousers into a second outfit.
- **A specification.** The output is pixels. DualFashion adds a caption, which is the nearest thing to a described garment.
- **A brief.** Both diffusion models are steered by a shopper's history on a retail site, not by a week, a dress code and the weather.
- **Permission.** Neither repository has a licence, and both datasets come from shopping sites. See [Fashion datasets](./fashion-datasets.md) for their terms.

They show that the field has seen the limit of retrieval. They are not parts to build with.

## 3. Products that start from a brief

These are the makers' own words. None was tested.

| Product                                                         | Starts from                                                                           | Gives back                                                                                       | Who pays                                                                                          |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| [SuitedRight](https://suitedright.com/)                         | "Answer 6 quick questions" on style, occasion, fit and budget. No wardrobe is needed  | "a personalized 8-piece capsule wardrobe with reasons for every pick"                            | "Every item links directly to Amazon." "Affiliate links support this site."                       |
| [The Capsule Report](https://thecapsulereport.com/index.php)    | A form: style, season, lifestyle, a budget tier, a palette and a free line            | "a complete, cohesive capsule wardrobe with specific piece recommendations"                      | "As an Amazon Associate I earn from qualifying purchases." The site has a "Shop the Capsule" page |
| [MYTH AI Collection Lab](https://myth-ai.com/collection-lab)    | Trend links, reports, moodboards and brand images, plus a list of the products wanted | "One brief, a whole collection", designed "as one consistent collection"                         | Credits. Made for "Fashion brands and retailers"                                                  |
| [Virse](https://www.virse.ai/tools/ai-fashion-design-generator) | A season, an audience and silhouettes                                                 | A set of styled looks that share "one palette and fabric story". It makes concepts, not patterns | Credits and paid plans. Made for designers, students, buyers and stylists                         |

SuitedRight has a second door for people with clothes: "Snap up to 8 photos of existing clothes" and get "outfit combos plus new items".

Two things stand out.

1. **The consumer tools are shops.** Both imagine the capsule and then sell it. A capsule made of things to buy is the opposite of the guide's method, where [buying comes at step 8](../learn/building-a-capsule.md#_8-name-what-is-missing) and only as a named gap.
2. **The design tools think in collections.** A brand's collection begins with a direction, a palette and a fabric story, and the garments follow. That is the closest working idea to a capsule drawn from a brief. Virse returns looks, though, not garments that are reused.

## 4. Human methods

[The Vivienne Files](https://www.theviviennefiles.com/2024/01/need-a-wardrobe-plan-for-summer-start-with-art-blue-on-white-white-on-blue-by-paolo-quaresima.html/) (Janice, 17 January 2024) plans a summer wardrobe from a painting by Paolo Quaresima.

1. **Start from a picture.** "maybe this painting is a good starting place".
2. **Take the palette from it.** Navy and white, bright blues as accents, and tan for shoes and bags because the client dislikes white leather.
3. **Build in clusters.** "assembling a 4 by 4 Wardrobe by choosing four 4-piece clusters": 16 pieces.
4. **Give each cluster a job.** "Each cluster will give her at least 2 outfits, and all of the clusters will be able to work together."
5. **Lay it out and check.** The pieces go into a grid, with sample outfits beside it.

The idea worth keeping is the cluster. It is a small group that must make outfits on its own and must also mix with every other group. That rule forces pieces to be shared before the wardrobe is full. The post shows real products with brand names and carries an affiliate notice, so take the method and leave the pieces.

### Where people start

Other writers begin somewhere else. Each row is a method a person has written down, and what it would mean as one run of the [experiment](#_11-a-first-experiment).

| Starts from           | Who                                       | The method                                                                                                                                                             | As a run                                                                                  |
| --------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| A scarf and a palette | The Vivienne Files                        | Choose a scarf and a palette, then "build three outfits, and then add four more garments". Thirteen pieces, with six more outfits shown from them                      | Ask for three outfits, then for four pieces that each join at least two of them           |
| A template            | The Vivienne Files, 4x4                   | "a 16-piece group of clothes chosen four pieces at a time": a "Core of Four" in each of two neutrals, an "Expansion Four" that joins them, a "Mileage Four" of accents | Give the skeleton by group and by colour role, not by category                            |
| One piece             | The Vivienne Files, Starting From Scratch | Eighteen numbered steps, from "A Nice Pair of Pants" and "Shoes" onwards, with a pause early on to look at the outfits so far                                          | Grow the design a piece at a time, and count the outfits before each new piece            |
| A hero piece          | Imogen Lamport                            | "I start with a hero and look for which basics work with it to create a variety of different outfits." A second hero then shows the gaps                               | Name one distinctive piece first, and let every other piece answer to it                  |
| Proportions           | Anuschka Rees                             | Twenty pieces. Choose the item combinations and the categories first, split the pieces evenly, then move some towards what is washed most often                        | Let the skeleton come from the week, and compare it with the skeleton we would have given |
| The person's week     | Justine Leconte                           | Ten steps. Seven are questions: weather, lifestyle, taste, body type, colours, what is owned, budget. The plan is step 8 and the shopping list is step 10              | This is the brief. Ours has no line for body type or budget                               |
| A number              | Un-Fancy; the 10x10 challenge             | Thirty-seven pieces for a season, or ten items worn for ten days in ten outfits                                                                                        | None. It is a test by wearing, which no model run can stand in for                        |

The links, with a line on each, are in [Inspiration](./inspiration.md#guides).

Three things recur. The palette is chosen before any piece. Pieces arrive in small groups, and each group is checked against what is already there. And the writer stops to look at the outfits before adding more. None of them writes the full list of pieces in one pass, which is what a model does when asked for "a capsule".

Most of these pages show womenswear, and nearly all sell something or carry affiliate links.

## 5. We have imagined one already

The [Everyday capsule](../learn/the-everyday-capsule.md) is an imagined capsule. No one owns it. It was made in this order:

1. **A brief.** Four sentences on the week, the dress code, the weather and the colours ([Write the brief](../learn/your-life.md#write-the-brief)).
2. **Pieces as descriptions.** Each has a name, a category, a colour, seasons, occasions, and one line on the cloth and the cut, such as "Mid-grey wool flannel, pleated, with a pressed crease."
3. **Outfits by key.** Five outfits name their pieces by id. No outfit has a picture of its own.
4. **One sheet of images.** All 16 pictures were [cut from one generated sheet](./sources.md#everyday-capsule-images), so they share a background and a framing. The guide's figures and the Canvas reuse the same 16 tiles.

It took a person to decide every piece, and real garments were used as references for the details. It still shows that the last two steps work: a described piece can be drawn once, and every outfit can be composed from those drawings.

## 6. Outfits first, and the arithmetic of three

One way to design from nothing is to imagine the outfits before the pieces. The brief lists the occasions. Each occasion gets a [styling formula](../learn/outfits.md#the-styling-formula). The pieces are whatever the formulas need, and a piece that two formulas can share is written down once.

The Everyday capsule shows what that gives, and where it stops.

<CapsuleFigure kind="tally" caption="The five saved outfits use 12 pieces 18 times. Only the White sneakers are in three." />

Five outfits fill 18 places with 12 different pieces. Seven pieces are in one outfit only. Designed outfit by outfit, a wardrobe is a row of separate looks. It becomes a capsule when the pieces are made to share.

For this experiment, turn the guide’s [three-outfit question](../learn/outfits.md#the-three-outfit-test) into an explicit constraint for the core roles (tops, bottoms and shoes). That gives a mathematical lower bound:

- **An outfit holds one top.** The Everyday capsule has six tops, so giving each top three outfits takes 6 × 3 = 18 outfits. Its three bottoms and three pairs of shoes need nine appearances each; 18 outfits allow this but do not guarantee it.
- **The floor is three times the largest group.** Whichever one-piece role has the most pieces sets the number. Counting places alone (14 pieces × 3 = 42 places, or 11 outfits of four) gives a floor that is too low.
- **Count combinations, not outfits.** A [combination](../learn/how-many-pieces.md#the-arithmetic) is one top, one bottom and one pair of shoes. Two outfits that differ only by the watch or the jacket are the same combination. Without this rule, swapping an accessory raises every count.
- **That is a third of what is possible.** With the Brown loafers the capsule has 6 × 3 × 3 = 54 combinations on paper. A design that passes names at least 18 of them.
- **The example names five.** The rest exist only on paper, which is why the guide tests the Burgundy shirt [by naming three more](../learn/outfits.md#the-three-outfit-test).

So a design that passes the test is not "five outfits and their pieces". It is a small set of pieces and a much longer list of outfits made from them. An outfit generator does not have to solve this. A capsule designer does.

Counting is the easy half. On paper every top already has nine combinations, so a design passes by listing the grid. The test only means something when someone says which combinations are worth wearing and which are ruled out, as the wearer with the spreadsheet did with [1, 0 and blank](./indie-capsule-apps.md#what-wearers-actually-tried). A model that approves all 54 has said nothing. A design should therefore name the pairs it rules out, each with a reason, as well as the outfits it keeps.

For this proposed experiment, the test is a constraint to investigate. In a real wardrobe it remains a question rather than a score, with exceptions for pieces that meet a specific need.

## 7. Who would do what

This is a split to test, not a plan.

| Step                             | Who              | Why                                                                                                                                          |
| -------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Write the brief and the palette  | The person       | It is their week. Everything after depends on it                                                                                             |
| Propose formulas and piece types | A language model | It can turn "smart casual, no suit, mild spring" into kinds of garment                                                                       |
| Hold the skeleton                | Code             | How many tops, bottoms, shoes and layers; which occasions must be covered                                                                    |
| Flag and count                   | Code             | Point out two pieces that look alike and leave the choice to the person; count combinations per piece; list what fails the three-outfit test |
| Draw the pieces                  | An image model   | One sheet, one tile per piece, keyed by the piece's id                                                                                       |
| Compose the outfits              | Code             | From the tiles, as `<CapsuleSheet>` does now. An outfit is never drawn as its own picture                                                    |
| Judge it                         | The person       | Taste, fit, comfort, and whether they would wear it                                                                                          |

Each part fails in its own way. A language model asked for ten outfits may write ten slightly different shirts. Code can force reuse and knows nothing about what looks good. An image model asked for an outfit may change the trousers between two pictures. Giving each one job keeps the failures apart.

### A piece that is only a description

The Canvas's piece already holds most of a described garment.

| What a design needs         | On the Canvas today                                                               |
| --------------------------- | --------------------------------------------------------------------------------- |
| Name, category, subcategory | Fields, from a fixed list                                                         |
| Colour                      | One of 14 names, with a custom swatch                                             |
| Seasons and occasions       | Fields, from fixed lists                                                          |
| Cloth, pattern, cut         | Free text in the description                                                      |
| Formality                   | Not a field. Learn teaches [a scale](../learn/versatility.md#the-formality-scale) |
| A picture                   | Optional. A piece without one shows its swatch                                    |
| Brand, price, link          | Not fields at all                                                                 |
| That it is imagined         | Nothing. A piece is owned, on the wishlist, or retired                            |

Two gaps follow. Cloth, pattern and cut would need short fixed lists before code could compare them; [Fashionpedia's vocabulary](./fashion-datasets.md#attributes-and-vocabularies) is the one to borrow from. And an imagined piece is not a wishlist piece. The [wishlist](../learn/buying.md#the-wishlist) is the person's own list of named gaps. A piece a model proposed has not earned that.

The same fields would serve both kinds of piece. On an imagined piece they say what is wanted. On a real piece they say what was observed.

A design made only of descriptions needs no image model. Each piece would show as a name and a swatch, or as a drawing made by code: see [Drawn pieces and learned taste](./drawn-pieces-and-taste.md#_2-drawing-a-piece-from-its-fields).

## 8. What could judge it

| Judge                         | What it can say                                                                                                                   | What it cannot                                           |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Code                          | Every occasion has an outfit; roles are filled; the palette is kept; each piece is in three combinations; which pieces look alike | Whether any of it looks right                            |
| A language model              | Questions about the design, as **Challenge the capsule** asks now                                                                 | Anything it can prove                                    |
| A learned compatibility model | A number for how alike two pieces are to pairs in its training data                                                               | Whether the capsule suits this person or this brief      |
| The person                    | Taste, fit, comfort                                                                                                               | Nothing is out of their reach, but only after wearing it |

Runway is the nearest learned model, and using it here is harder than it looks.

- **Its API takes catalogue ids.** `POST /compatibility` looks both items up in its database and answers 404 for anything else.
- **The way in exists but is not wired.** Its service can embed a garment from an image and a line of text alone (`embed_image`), which is how it handles items the graph never saw. No route calls it.
- **Its training data is far from our example.** It learned from Polyvore, where [about 3% of pieces are menswear](./fashion-datasets.md#what-the-outfits-look-like) and every picture is a product photo. A generated drawing of a navy oxford shirt is a long way from that.
- **It has no licence.** It can be read, not reused.

Its own README reports 0.848 AUC and 62.3% on fill-in-the-blank. Those are the author's figures for real Polyvore outfits, and they say nothing about imagined ones.

An imagined capsule also cannot be worn. [Fit comes first](../learn/fit-and-fabric.md#fit-comes-first) in the guide, and no description settles fit. Passing every check means the design is consistent. It does not mean the capsule holds.

## 9. Back to the wardrobe

A design is only useful to a person once it meets their clothes. Each imagined piece gets one of three answers:

| Answer                  | Example                                                             | What follows                                                    |
| ----------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------- |
| You own it              | The design asks for grey wool trousers; the Grey trousers are there | The owned piece takes the place                                 |
| You own something close | It asks for a brown loafer; the Black loafers are there             | The person decides whether close is enough                      |
| You own nothing like it | It asks for a smarter layer for a cold Meeting day                  | A gap, named by type. The three-outfit test decides if it stays |

This step is where the idea is most at risk. A design with many gaps is a shopping list, which is how the products in section 3 earn their money. Three limits would keep it honest:

- A gap names a type of piece, never a product, a brand or a price.
- The match is shown before the gaps, so the first thing the person reads is how much they already have.
- Nothing moves to the wishlist unless the person moves it.
- A stand-in is judged in its outfits, not alone. When the Black loafers take the place of a brown loafer, every outfit that used the imagined piece is looked at again.

For most readers the wardrobe comes first: the guide's method starts with an audit and buys nothing until step 8. A brief-first design suits fewer cases. It can show a beginner what a brief turns into. It can help someone whose life has changed, with a new job or a new climate. And it can serve as a yardstick to hold a real wardrobe against.

## 10. What it would ask of our rules

The Canvas's AI rules were written for a model that questions a board. Imagining pieces meets them like this:

| Rule today                                        | An imagined capsule                                                                       |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| The person decides; AI never writes to the board  | Holds, if the design lives outside the board and the person moves pieces in one at a time |
| AI output is marked as AI and kept in memory only | Strained. A design the person wants to keep must be stored somewhere, clearly marked      |
| Silence is not approval                           | Holds, and matters more: a design that passes every check has still never been worn       |
| No invented pieces, brands, prices or links       | Broken for piece types. It can still hold for brands, prices and links                    |
| Bring your own model                              | Holds for text. Pictures need an image model, a kind of provider the Canvas does not have |

Two routes stay inside or close to the rules:

1. **Outside the app.** Designs are made as files, by us, for testing. They give the Canvas boards of a realistic size with pictures we may use, which [the datasets page](./fashion-datasets.md#pictures-for-testing) found hard to get. No rule changes. The guide keeps its one example.
2. **A separate space beside the Canvas.** A person writes a brief and explores a design there. Nothing in it is owned or wanted until they say so. This needs the fourth rule rewritten and the second one reconsidered.

Neither is chosen here. The experiment below comes first in both cases.

## 11. A first experiment

Use the Everyday capsule's brief and hide its pieces and outfits.

1. Give a language model the brief and the Canvas's categories, colours, seasons and occasions.
2. Ask for the pieces, each as a description in the Canvas's fields, and for the outfits that use them by key.
3. Ask for the pairs it rules out as well, each with a reason, as [section 6](#_6-outfits-first-and-the-arithmetic-of-three) argues.
4. Let code flag pieces that look alike, count combinations per piece, and list what fails.
5. Draw one sheet for one of the results, and lay it out with the existing figures.

### What to vary

| Varied       | Values                                                                                                                 | Why                                                                                                                                                 |
| ------------ | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| The skeleton | Given (six tops, three bottoms, three pairs of shoes, one jacket, one accessory), or left to the model                 | A given skeleton may only hand our example back to us                                                                                               |
| The order    | Outfits first; pieces first; or grown from a small core, a few pieces at a time with a count of outfits between rounds | [Section 6](#_6-outfits-first-and-the-arithmetic-of-three) shows what outfits first risks, and the [human methods](#where-people-start) mostly grow |
| The model    | A small local model and a large one                                                                                    | The Canvas puts a local model first, so it matters whether a small one is enough                                                                    |
| The repeat   | Three runs of each                                                                                                     | One run says nothing about how steady the answer is                                                                                                 |

That is 2 × 3 × 2 × 3 = 36 runs for one direction, and 108 for three directions (more tailored, more relaxed, fewer colours). The grown order takes several calls for each run.

Start with six runs: each order once on each model, with the skeleton given. Read all six by hand, correct the prompt and the fields asked for, and only then run the rest. A full batch on a poor prompt wastes a night and proves nothing.

### Before it is run

The project's testing rule is "No evals". A script that is run once by hand and never in CI would be an exception, and that is the owner's to grant. If it is granted, the script and its prompts belong in `scripts/`, the raw answers in the git-ignored `.the-third-outfit/`, and the findings on this page.

What to read from it:

| Question                                                  | Why it matters                                                                                            |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Is every piece valid in the Canvas's lists?               | A design that needs fields we lack tells us which fields to add                                           |
| How many pieces reach three outfits before code steps in? | Shows whether the model shares pieces by itself or writes separate looks                                  |
| Do three runs of one brief agree?                         | A design that changes each time is a suggestion, not an answer                                            |
| Does a given skeleton change the result?                  | If the open runs land on the same counts, the skeleton can be dropped from the prompt                     |
| Which order shares pieces best?                           | It tells a later tool how to ask                                                                          |
| Is the small model enough?                                | If only a large model gives a usable design, the idea does not fit a local-first app                      |
| Do the ruled-out pairs make sense to a person?            | A reason that reads well is not a correct judgement. Someone has to look                                  |
| Do the three directions differ, piece by piece?           | If they return the same list, the model is repeating the capsule every article prints                     |
| How close is it to the real Everyday capsule?             | The brief names the colours, so some overlap is given. The interesting part is what differs               |
| Does it add a second layer?                               | The brief says "mild, changeable". The example has one jacket, and the guide names that as its hidden gap |

A poor result is useful too. If three directions come back as one generic list, the value is in the brief and the checks, not in the generation.

## Would generated capsules make a dataset?

[No public dataset records capsules](./fashion-datasets.md#findings-at-a-glance), so the idea is tempting. It splits three ways.

- **As test boards: yes.** Synthetic boards are what the tests ask for, and generated pictures carry no retailer's rights.
- **As examples to read: perhaps.** A reviewed design could show a method, as the Vivienne Files posts do. In the guide it would be a second scenario, which the guide does not allow today.
- **As evidence or training data: no.** A capsule a model wrote records what the model thinks a capsule is. Training on it teaches a model its own habits. The missing data is still what people chose, rejected and wore.

## Claims that did not hold

Earlier summaries of this question made claims the sources do not support.

- **"Text2Outfit generates outfits."** It plans an outfit from text and then retrieves existing products.
- **"DiFashion and DualFashion can be built on."** Neither repository has a licence, and both learn from shopping sites' data.
- **"Runway can score an imagined garment."** Its API accepts only catalogue ids. The function that embeds a new image has no route, and the model has not been tried on generated pictures.
- **"The garment concept is missing from our data model."** A Canvas piece without a photo is already most of one. What is missing is a few fixed lists and a way to mark a piece as imagined.
- **"Generated capsules can stand in for a capsule dataset."** They can test software. They cannot show what works for a person.
- **"OutfitGAN draws a garment to complete an outfit."** Probably, but its pages could not be opened, so it is unconfirmed here.
- **"Lee Vosburgh's own 10x10 example."** The post that was linked is another blogger's. Un-Fancy, which co-hosted the challenge, credits Lee of Style Bee as its creator; her own page was not found.
- **"Zil Noir's 20 pieces and 20 outfits is a reference capsule."** The post names no author, its text follows one template throughout, and several product links repeat or are broken. It is not linked.
