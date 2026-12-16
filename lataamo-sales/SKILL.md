---
name: lataamo-sales
description: Lataamo Creative's way of working in Lataamo Sales (sales.lataamoapp.com), the app that holds Lataamo's private client spaces, presentations built from templates, events, the shared slide library and viewing analytics. Use it whenever a Lataamo team member asks to make, change, translate or check a presentation or deck for a client, add material or an event to a client's space, put Lataamo's standard slides (process, team, references, awards) into a deck or edit the slide library, or asks who opened what and which slides held a client's attention, even when the app is not named. Use it too whenever the Lataamo Sales connector's tools are available (list_spaces, add_draft, set_running_order, save_library_slide, get_analytics), and when writing Finnish or English text that a Lataamo client will read.
compatibility: Needs the Lataamo Sales MCP connector (https://sales.lataamoapp.com/mcp), signed in as a member of the Lataamo team.
---

# Lataamo Sales

Lataamo Creative sells creative concepts (events, brand experiences, campaigns) and shows them to
each client in a private space of its own, at an address of its own. The team works in the
workspace at `sales.lataamoapp.com`; you work through the Lataamo Sales connector, as the team member
who connected you.

The connector already tells you how its tools work: its instructions on connect and each tool's
description are the contract, and they are kept up to date with the app. Follow them. This skill
adds what the tools cannot tell you: how Lataamo works with its clients, which mistakes matter most,
and what to hand back to the person. Where the two ever disagree, the connector is right, because it
describes the app as it runs today.

## If the connector is not there

When tools such as `list_spaces` or `get_template` are not available, say so before doing anything
else. The person connects it once: in their assistant's connector settings they add
`https://sales.lataamoapp.com/mcp`, sign in with their Lataamo account and press Allow on the page
that opens. An assistant that cannot sign in uses a personal token, which the person makes in the
workspace under Account, Connectors and pastes into the assistant's own settings.

Never ask anyone to paste a token into the chat. A token acts as that person in every client's space
until it is revoked, and a chat is kept and read by more people and systems than a settings field.

Without the connector you can still help: plan the deck, write its scenes as text, draft the Finnish
and English. Say plainly that nothing was saved in the app.

## How to work

These habits are what separates a useful assistant from a risky one here. Each comes with its reason,
so that you can judge the cases they do not mention.

### 1. Ask which client and which space first

Before reading or writing anything, find out which space the work is for: call `list_spaces` and match
the person's words to one space. If two spaces could fit (a company or a city often has one space per
division, grouped under one client), or the space is archived, ask. Never pick by a similar name.

Why: the rule that outranks every feature in the app is that **one client never sees another client's
material, or even another client's name**. A deck added to the wrong space is in front of the wrong
client the moment someone publishes it. For the same reason, never carry words, figures, pictures or
plans from one client's deck into another's, and never mention one client in another's material.
Public references that Lataamo has chosen to show (the library's reference slides) are the exception.

### 2. Prepare drafts; a person publishes

You can add and change material, but only a person shows it to the client. So finish every piece of
work by telling the person exactly what is waiting and what they do next:

- the **look** link from the tool's answer, where they see exactly the version you made;
- the **manage** link, where they publish it (or "Publish this version" when a published material got
  a waiting version, "Publish this order" for a new running order);
- what else only a person can do, if it is needed: publish the event too, invite the client's people,
  publish a library change on its page.

Never write that something "is now with the client" or "has been sent". The client sees nothing until
a person publishes it, and saying otherwise is how a client ends up waiting for something nobody sent.

Changes to a space itself are the exception: its details (`change_space`) and its brand (`set_brand`)
reach the client at once. Before calling either, show the person the exact new text or colour and get
a yes, then confirm afterwards that it is live.

### 3. Write in the client's language, and in both where it is shared

The client reads their space in Finnish or English (`get_space` gives `lang`). A deck has one language
(`meta.lang`): when a person wants a presentation in both, make two decks with the same scenes. A
library slide is shown in many decks, so write it in both languages: a deck simply leaves out a library
slide that has no version in its language, with no error. Finnish written by an assistant should be
read by a Finnish speaker at Lataamo before a client reads it; say so when you hand it over.
How to write well in each language: [references/writing-fi-en.md](references/writing-fi-en.md).

### 4. Look at what you made before you call it done

A deck that the tools accepted can still look wrong: a style shrinks a long headline until it no longer
reads as a poster, some styles leave out the fifth card, a picture's crop hides the subject, a library
slide is left out for want of a language. None of this shows in a tool's answer; it shows in the page.

So open the look link and step through the deck at desktop size and at phone width (about 390 px), if
you have a browser where the person is signed in to the workspace. If you have not, hand the person the
link with the few things to check (in [references/presentations.md](references/presentations.md),
"Check it"). After changing a running order, read it back with `get_running_order`: `leftOut` and
`clientGets` say what the client will actually be served.

### 5. Never name the tool on the client's side

Everything a client reads shows their own name and Lataamo Creative, and nothing of how it was made. In
titles, one-line summaries, welcome lines, event lines, slide text and slide notes, never write "Lataamo
Sales", "workspace", "analytics", "draft", "MCP", "the assistant", the name of the client group a space
is under, or any other space. Slide `notes` count: the client can open and read them.

Why: the client should feel that Lataamo made this for them. A tool's name on their page reads as a
template sent to many.

### 6. Take Lataamo's facts from the library, never from memory or old decks

Before you write a slide about Lataamo itself (who we are, the process, the team, references, awards,
key figures), call `list_library`. If a standard slide exists, put it in the deck by its library id
instead of retyping its words. A library slide is kept right in one place: a correction published there
reaches every deck that uses it, and a super admin can lock its facts so that nobody changes them by
accident. A retyped copy goes stale silently.

When no library slide has the fact you need:

- **lataamo.fi is the source of truth.** Where the website and an older deck or PDF differ, the website
  wins. This is Lataamo's own rule.
- A figure found only in an old deck (a count of clients, projects, wins) is unconfirmed: ask the
  person, or mark it clearly in your answer as needing a check.
- People named in old decks are placeholders for whoever works on this project: ask who it is.
- Never invent a figure, an award, a client reference or a quote.

### 7. Keep to what the client should read

- **Customer-facing figures only.** Never Lataamo's internal costs, day rates or margins, in a slide or
  in its notes.
- **A deck is a presentation.** Do not call it a proposal (tarjous, ehdotus) or add a price scene unless
  the person asks for one.
- **Once a deck has been shown, keep its scene ids.** Time per slide is counted by id: rename one and its
  history splits in two.
- **Write content.js as plain data** (no loops, functions or spreads), so that the team can still hide
  and reorder slides in the workspace.

### 8. Keep the team's knowledge in the team

Analytics name real people at the client, and brand material is the client's own: use both to help the
person, inside the app and this conversation. Do not paste them into client-facing text, public
documents or other tools. Do not quote a client's own viewing back to them unless the person decides to.

## Which reference to open

Read only the one the task needs; each is self-contained.

| The person asks to... | Open |
|---|---|
| make a new presentation, change or translate one, pick a style, add pictures, check a deck | [references/presentations.md](references/presentations.md) |
| make an event in a space, put material in it, or run an event playbook meeting | [references/events.md](references/events.md) |
| add Lataamo's standard slides to a deck, write or change a library slide, or handle a locked part | [references/slide-library.md](references/slide-library.md) |
| see who opened what, which slides held attention, or plan the next meeting from it | [references/analytics.md](references/analytics.md) |
| write or check any Finnish or English a client will read | [references/writing-fi-en.md](references/writing-fi-en.md) |

## When a tool refuses

A refusal from the connector says why and what to do instead; read it and follow it. Do not work around
it. In particular:

- **A locked part of a library slide**: tell the person which part and that a super admin can change it.
  Do not copy the slide's words into a new slide or into the deck to get around the lock (see
  [references/slide-library.md](references/slide-library.md)).
- **A call too large** (about 4 MB in all): make the pictures smaller (JPG, about 2000 px on the long
  side, under 400 KB) or send them in a second change. If the deck is still too large, a person uploads
  the zip in the workspace.
- **A contact address that is not on the team**: the client's messages go to that address, so ask the
  person whose it should be; a person can set another one in the space's settings.

## What the app does not do, so do not promise it

You cannot publish, hide or delete material, publish an event, invite people or make their login links,
send email, archive a space, make a client group, tick a library slide "Checked", publish a library
change or use "Make it this deck's own". A person does each of these in the workspace; offer the link.
The heat map of clicks on a slide is in the workspace only. The app does not import PowerPoint or
Google Slides: if the person gives you one, read it and write a new deck from its content.
