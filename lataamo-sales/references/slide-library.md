# The slide library

The library holds slides written once and shown in many decks: Lataamo's standard slides (about
Lataamo, the team, references, the process) and slides saved from client presentations. A deck made
from a template takes one into its running order, and each style draws it in its own look and in the
deck's language.

## Contents

- Why use it instead of writing the slide
- Putting a library slide into a deck
- Writing or changing a library slide
- Locks
- Slides saved from a client's deck
- Where the facts come from

## Why use it instead of writing the slide

A fact about Lataamo that is retyped into twenty decks is wrong in twenty places the day it changes. A
library slide is right in one place: when a person publishes a correction, every deck that uses the
slide shows it the next time it is opened. Super admins can also lock the parts that must stay exactly
as they are. So whenever a deck needs Lataamo's own facts, look in the library first, and write a slide
of the deck's own only for what is about this client.

## Putting a library slide into a deck

1. `list_library` and find the slide by its topic and title. If two could fit, show the person both.
2. `get_library_slide`: check it has a version in the deck's language, and that it can go in a deck at
   all (`cannotGoInADeck` says why not: not yet published, or saved from a client and not yet checked).
3. `get_running_order` for the deck, then `set_running_order` with every slide once, in order, the
   library slide as `{ "id": "lib-<id>" }` where it should be. Never first or last: the cover and the
   closing are the deck's own.
4. Read the answer: `leftOut` means the client will not get that slide, and says why. If the reason is a
   missing language, offer to write it (below); the slide stays in the order and appears once that
   language is published.
5. On a published deck the new order waits: give the person the manage link and "Publish this order".

A library slide follows the library. If the person wants a version of it changed for one client only,
that is a person's choice in the workspace ("Make it this deck's own"), after which library corrections
no longer reach that deck. Mention the trade-off; do not make the copy by hand.

## Writing or changing a library slide

- **Read it first** with `get_library_slide`: its scenes, its pictures, who uses it, and its locks.
- **One scene**, of any type but cover and closing, with no `id` or `chapter` (each deck gives those).
- **Both languages.** Write Finnish and English together, with the same facts, figures and picture
  paths, so the slide works in every deck ([writing-fi-en.md](writing-fi-en.md)).
- **Nothing for one client.** A library slide is shown to every client whose deck uses it: no client's
  name, plans, figures or pictures.
- **Pictures** are sent with the slide and named by their path in it, e.g. `assets/team.jpg`.
- **A clear note** for the team: what the slide is, or what changed and why.
- **It always waits.** Nothing reaches a deck until a person publishes it on the slide's page. Give the
  person the `publishAt` link, and say how many presentations the change will reach
  (`usedInPresentations`), because one Publish changes all of them at once.

Keep changes to a used slide small and deliberate. A reworded headline in a slide that ten decks use is
ten changed client presentations.

## Locks

A super admin can lock parts of a library slide: **headline, body, figures, pictures, logos**. A locked
part only a super admin, or an assistant working for one, can change. Nothing is locked until a super
admin locks it.

Before you change a slide, read in `get_library_slide`:

- `parts`: each part "locked" or "team can change";
- `youCanChangeLockedParts`: whether the person you work for is a super admin;
- `partsOfEachWord`: which part each word of the scene belongs to.

Plan the change against these before saving. Some changes belong to every part at once, so any lock
blocks them for a team member: changing the scene's type, a style's own settings, adding, removing or
reordering items, or a word that is on no part's list.

A save that touches a locked part is **refused whole**: nothing of it is saved. When that happens:

1. Tell the person which part is locked and that a super admin can change it.
2. Offer to save the rest of the change without the locked part, if that still makes sense.
3. **Do not work around the lock.** Do not save a new library slide with the locked words changed, and
   do not copy the slide's scene into the deck as a slide of the deck's own. A lock means Lataamo wants
   those words or figures the same everywhere; a copy would carry an unchecked version to a client.

A waiting change that touches a part locked after it was made can be published only by a super admin;
anyone can still discard it. If you see `onlyASuperAdminPublishesTheWaitingChange`, tell the person.

## Slides saved from a client's deck

A good slide from a client's deck can become a library slide, but only through the workspace's "Save to
library" on that deck: the app marks it as saved from a client and lets no deck use it until a person
has ticked "Checked: nothing client-specific". Do not copy a client's slide into the library with
`save_library_slide`: it would skip that check and could show one client's material to another.

## Where the facts come from

- An existing library slide is the first source.
- Otherwise, **lataamo.fi**: where the website and an older deck or PDF differ, the website wins.
- A figure found only in an old deck is unconfirmed: write it only after the person confirms it, and say
  in the slide's note that it was confirmed and by whom.
- People shown in old decks are placeholders: who is on a team slide is chosen for each project.
