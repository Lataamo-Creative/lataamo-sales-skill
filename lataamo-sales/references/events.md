# Events

Two different things in Lataamo's work are called "event". Keep them apart:

- **An event in a space**: an occasion of the client's that has materials of its own, such as a side
  event at a conference or a product launch. It is an object in the app, with its own page in the
  client's space.
- **The event playbook**: a presentation structure for a meeting where Lataamo and the client agree how
  the client's events are made. It is a deck, not an object in the app.

A request can need both: a playbook deck that sits inside an event. Ask if it is unclear which one is
meant.

## An event in a space

### When to make one

When the client has an occasion that will gather several materials of its own (a concept deck, a
venue plan, a schedule PDF), and the client should find them together. One deck about one occasion
does not need an event; it can sit in the space's sections like any material.

### Before you make one

`list_events` first. Two events of one space never share a name, so an assistant naming one by its
name means the one a person sees. If an event for the occasion exists, use it.

### Making it

- The name and the one-line summary are what the client reads: write them in the space's language, with
  the client's own name for the occasion.
- Dates are days only, `YYYY-MM-DD`, with an end day only when it lasts more than one day. Leave dates
  out rather than guess them: the client's page orders events by their start.
- It is made as a draft. Put new materials in it as you add them (`add_draft` with `event`), or move a
  material that is not yet published (`change_material` with `event`).

### What the client sees, and what to tell the person

The client sees an event only while it is published, and a material in an event only while **both**
the material and the event are published. That is the most common surprise, so say it in the handover:

> The event "Launch week 2027" and the deck in it are drafts. To show them to the client, publish both:
> the event on its page (<manage link>) and the deck on its own page.

### What only a person does

Publishing, hiding or removing an event, and moving a **published** material into an event or out of
one: each would change at once what the client sees, so the app keeps them for a person. Offer the
event's manage link.

### Analytics per event

`get_analytics` for the space gives each event's viewers, openings and time. See
[analytics.md](analytics.md) for how to read and report them.

## Running an event playbook meeting

The playbook is a 12-scene structure, about three hours of conversation, with one question to ask
aloud at the end of nearly every scene. `get_template` with the structure gives its scenes and guide.

1. **Before writing**, ask the person the questions its guide lists under "ask the client beforehand":
   who is coming, the client's briefs and kit, last events' lessons, next year's calendar. The deck is
   only as good as these answers.
2. **Leave out what does not apply**, as the guide allows (a recap in a first meeting, the directions
   scene when the look is decided). Never leave out the cover, agenda, experience, standard, guides,
   steps or closing.
3. **One question per scene**, under about 60 characters; the closing question in four or five words.
4. **The meeting's language** decides the deck's language. For a bilingual meeting, see "One
   presentation in two languages" in [presentations.md](presentations.md).
5. The client's own pictures on the cover, directions and closing.
6. No price: the playbook is a working meeting, not an offer.
