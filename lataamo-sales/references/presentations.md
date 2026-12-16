# Presentations and templates

How Lataamo makes, changes and checks a client presentation in Lataamo Sales. The connector's
`get_template` gives the content schema, the style's guide and its limits: read those for the exact
fields. This file is about the choices around them.

## Contents

- Before you write
- Choosing a style
- Structures
- Writing the scenes
- Pictures and logos
- One presentation in two languages
- Changing a presentation
- The running order
- Check it
- Hand it over

## Before you write

1. **The space.** `get_space` gives the language the client reads, the contact, the brand (colour,
   light or dark), the sections, and the materials already there. Look at what is there: a new deck
   often follows an earlier one, and its words and pictures are the client's own.
2. **What the deck is for.** Ask, if the person has not said: who will see it, in which meeting, what
   should be decided or felt by the end. A deck is any presentation (an introduction, a concept, a
   workshop, a review), not only a pitch.
3. **What the person has.** The brief, notes from the last meeting, the client's pictures. Use the
   client's own words for their own things.
4. **Lataamo's own slides.** If the deck needs slides about Lataamo (who we are, the process, the team,
   references), check the library first ([slide-library.md](slide-library.md)): those go in by id, not
   as text you write.

## Choosing a style

Start from the default style, Lataamo, unless the person asks for another. Know what each choice means:

- **Lataamo** is always in Lataamo's own colours (orange, purple, white paper), whatever the client's
  palette. The client appears as a logo and in the pictures. It suits Lataamo presenting itself: an
  introduction, credentials, a workshop Lataamo runs.
- **When the deck should look like the client**, pick a style that takes the client's palette: Lumen,
  under General, suits most clients. Offer this when the person says "in their colours" or "in their
  look".
- **A Customers style** belongs to that one customer. Use it for no one else, even if it looks right.
- **A Creative style** only when the person asks for something creative or unusual.

`list_templates` lists them with a line about each and a link to its example; send the person the
example link when they are choosing.

## Structures

A structure is a ready order of scenes for one kind of meeting, and it works in any style. The event
playbook is one: a meeting where Lataamo and the client agree how the client's events are made. When a
request matches a structure, use it, and before writing, ask the person the questions its guide lists
("ask the client beforehand"). See [events.md](events.md) for running that meeting.

## Writing the scenes

- **One idea per scene.** 5 to 12 scenes is the range every style is tested with. The cover is first
  and the closing last; everything between is optional.
- **Short headlines.** One or two lines of a few words. Styles shrink a long headline to make it fit,
  and a shrunk headline no longer reads as a poster. Finnish compounds get long: choose short words.
- **Concrete over general.** Dates, places, numbers, names of things the client will recognise. The
  example decks for the invented client Merluma show the tone: short sentences, the client's world,
  no sales talk. Learn the form from them; never their words.
- **Notes are public.** `notes` on a scene show in the Notes panel, and the client can open it. Write
  there only what you would say in the room.
- **Options** are shown as optional cards (the examples mark them "Optio"), not mixed into the plan.
- **No price unless asked**, and then only the figure the client is meant to see, as live text in the
  price scene.

## Pictures and logos

- The client's own pictures and logo only. The logo comes from the space's brand (`get_brand`) and is
  used as the file is. Never draw, trace or recolour a logo.
- The style's example pictures belong to the invented example client; the app refuses a deck that
  still points at one.
- JPG for photos, about 2000 px on the long side and under 400 KB; transparent PNG or SVG for logos.
  One call carries about 4 MB in all, so small pictures also keep the deck to one call.
- If you have no suitable picture, leave the field out rather than use a stand-in (Lataamo closes up
  around a missing picture; the style's guide says what others do). Tell the person which scenes
  would be better with one.

## One presentation in two languages

A deck has one language. When the person wants the presentation in Finnish and in English:

1. Write the Finnish and the English decks with the **same scenes and the same scene ids**, so the
   running orders and the time per slide can be compared side by side.
2. Ask whether both go to the same space. The space's own pages are in the space's language either way.
3. Give each its title in its own language, so that the team can tell them apart in the list and the
   client sees a title in the language they read.
4. Every fact and figure is the same in both. Translate meaning, not word order
   ([writing-fi-en.md](writing-fi-en.md)).

## Changing a presentation

- `get_material` first: it says which style the deck was made from, which version is newest, and
  whether one is waiting for a person. Then read that style's guide with `get_template` if you change
  more than words.
- Change only what was asked, and send only the files that changed, with a note the team will
  understand later ("Shorter cost scene, smaller heading").
- If the deck is published, your change waits as a new version: say that the client still sees the
  old one until the person publishes yours.
- To undo, start a new version from an earlier one (`from_version`). Once a person publishes, the steps
  in between are removed, so undo before that.
- To move a deck to another style, make a new draft in that style from the same `content.js`, and let
  the person compare; check the new style's guide, since each style has its own limits and options.

## The running order

A deck made from a template can have its slides reordered and hidden without a new version. Prefer
hiding over deleting when a slide is not right for one meeting: it keeps the slide and its history.
The cover stays first and the closing last. On a published deck a new order waits for a person to
publish it, as a version does.

## Check it

Open the look link at desktop size (1440 x 900, then 1280 x 720) and at phone width (about 390 x 844)
and step from the cover to the closing. If you cannot open it, give the person this list:

1. Nothing is cut off, and no headline has shrunk into small type (then shorten it).
2. The client's logo reads on the cover.
3. Every picture shows its subject; if not, set its `focus`.
4. The notes say only what the client may read.
5. The last scene shows the right contact (it comes from the space; if it is wrong, the space's contact
   is what to change).
6. Library slides are there in the deck's language (`get_running_order`: nothing `leftOut`).
7. With a price: the figure is there at once and is the one agreed.

## Hand it over

End with a short message the person can act on, for example:

> The Finnish deck "Avoin telakka 2027" is in Merluma's space as a draft (version 1).
> Look at it here: <look link>. Publish it to Merluma here: <manage link>.
> Please check: the cover picture's crop, and the Finnish of the timeline scene.
> Merluma's people are not invited yet: that is done on the space's People & access page.
