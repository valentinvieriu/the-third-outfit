---
title: Using the Canvas
description: How to add clothes, build a capsule and save outfits.
---

# Using the Canvas

The [Canvas](./index.md) is your place to plan a wardrobe. It helps you see your clothes together, remember outfits and notice gaps. It does not tell you whether your wardrobe is good.

If you are new, choose **Start demo** to explore the illustrated [Everyday capsule](../learn/the-everyday-capsule.md). To build your own, use **Wardrobe**, **Capsules** and **Outfits**. You can start by adding what you own, or create a capsule for a purpose first, then choose what belongs in it.

## Wardrobe

Start by adding pieces you already own. There is no need to catalogue everything at once. Each piece has a name, category and subcategory, colour, seasons, occasions, status, description, notes and an optional photo.

- **Add piece** asks for a name and category, then opens the piece so you can add details such as its colour, seasons, occasions, notes and photo.
- **Add from photos** creates a draft from each photo, named after its file. Review and save each one, or discard it.
- Use search, filters and grouping to find your pieces by category, colour, season, occasion or status.

A piece has one of three statuses: owned, wishlist or retired. Retired pieces stay in the wardrobe but are hidden unless you filter for them.

## Capsules

Pick a group of pieces for a particular season or purpose. You can use your whole wardrobe as one capsule, choose several overlapping capsules, or leave pieces outside every capsule. Reuse a piece without adding it to the wardrobe again. A wishlist piece in the capsule appears as a piece **to get**. If you buy it, change its status to **Owned** in Wardrobe; it can then be used in any capsule. If you are simplifying your wardrobe, try a smaller capsule first without removing the pieces outside it.

The capsule page shows your pieces, colours and outfits, plus counts and gaps. **Possible combinations** counts combinations of owned tops, bottoms (including skirts) or dresses, and shoes; it does not count outfits you would necessarily wear. If you have no shoes, it counts clothing combinations and reports the missing role separately.

The app reports gaps it can identify from the data:

- No top, bottom or shoes (a dress counts as a top and a bottom).
- An owned piece that none of the capsule’s outfits uses.
- An outfit that uses a piece outside the capsule.
- A retired piece or one still to get.

Use these as questions. An empty list of gaps does not mean the capsule works, and a gap does not automatically mean you need to buy something. The [method](../learn/building-a-capsule.md) helps you decide what to do.

## Outfits

Build a complete outfit in two steps:

1. **Compose.** Choose pieces from a capsule or the whole wardrobe. Put them in roles: top, bottom, outerwear, shoes, bag, belt and accessories.
2. **Describe.** Give it a name. Add a styling formula, why it works, occasions, seasons, the source of the idea and whether it is a draft or ready to wear.

Nothing is saved until you press **Save outfit**.

The **Outfits** gallery shows the pieces together, using their photos when available and colour swatches otherwise. Select an outfit to revisit it in the builder. Saving an outfit does not record that you wore it.

## AI, with your own model

AI is optional. You can use every part of the Canvas without it.

Open **Model settings** to choose a model: one on your computer (Ollama, LM Studio), a hosted provider with your own key, or the scripted **Demo**. Your browser communicates directly with the provider you choose.

There are two ways to use it:

- **Challenge the capsule**, on a capsule’s page, asks up to three questions about your selection. Use them to consider gaps or assumptions that you might have missed.
- **Suggest pieces**, in the outfit builder, proposes pieces for a request such as "dinner out, no jacket". The model may only name pieces you own; code drops anything else and tells you what is missing. **Use these pieces** puts the suggestion in the unsaved builder. You can change it, discard it or save it yourself.

AI never changes your saved board. Its answers are not stored. If it has nothing to point out, that does not mean it approves the capsule.

## Start demo, export, import

**Start demo** loads sixteen pieces, the Everyday capsule for Spring 2027 and five outfits. It is deliberately unfinished: a shirt is in no saved outfit and a pair of shoes is still to get. Explore those two gaps before deciding what you would change. You can replace or remove a demo image in the piece editor. [Image sources](../research/sources.md#everyday-capsule-images) are in Research.

**Clear** empties the board. Both loading the demo and clearing the board can be undone.

**Export** downloads your board as a JSON file. Tick **Include photos** if you want the uploaded photos in the backup too. Demo images remain available from the site.

**Import** loads an exported file and replaces what is on screen. Export your current board first if you want to keep it.

## Where the data lives

The board is saved in this browser’s local storage (the key is `capsule-planner:board` for compatibility with earlier versions). Uploaded photos are saved in IndexedDB. The demo images are served with the site.

Another browser starts empty. Make regular exports if you want a backup or want to move your board to another device. Clearing browser data may remove your saved board.

If you use a hosted AI model, the relevant information is sent to that provider. The site itself does not relay the request or supply a key. Your own key stays in memory unless you choose to remember it.

The app’s categories, colours, seasons, occasions and outfit roles are adapted from [Sardrobe](../research/sources.md#sardrobe).

For help making decisions about the clothes themselves, return to [Learn](../learn/index.md).
