# What the Lataamo Sales tools would return in this test

## list_spaces
```json
{
  "spaces": [
    { "address": "merluma", "name": "Merluma Oy", "lang": "fi", "archived": false, "client": null, "manage": "https://workspace.example/spaces/merluma" },
    { "address": "merluma-2025", "name": "Merluma Oy (2025)", "lang": "fi", "archived": true, "client": null, "manage": "https://workspace.example/spaces/merluma-2025" }
  ],
  "clients": []
}
```

## get_space { "space": "merluma" }
```json
{
  "address": "merluma", "name": "Merluma Oy", "lang": "fi", "archived": false,
  "welcome": "Tervetuloa! Täältä löydätte kaiken, mitä olemme valmistelleet teille.",
  "contact": { "name": "Myyjä Esimerkki", "role": "Account Director", "email": "contact@example.com", "phone": "" },
  "company": { "name": "Lataamo Creative" },
  "brand": { "accent": "#35d3cb", "dark": false, "mode": "light", "logo": { "file": "spaces/merluma/logo.png" }, "website": "merluma.example" },
  "sections": ["Esitykset", "Materiaalit"],
  "materials": []
}
```

## list_templates (shortened)
```json
{
  "templates": [
    { "style": "lataamo", "number": "01", "name": "Lataamo", "category": "lataamo", "default": true },
    { "style": "lumen", "number": "04", "name": "Lumen", "category": "general", "modes": ["light", "dark"] },
    { "style": "atlas", "number": "05", "name": "Atlas", "category": "creative" }
  ],
  "structures": [ { "structure": "event-playbook", "name": "Event playbook" } ]
}
```

## list_library
```json
{
  "slides": [
    { "id": "p7k2q9", "inDecks": "lib-p7k2q9", "topic": "Process", "title": "Lataamon prosessi", "languages": ["fi", "en"], "version": 2, "usedInPresentations": 4 },
    { "id": "a1w4r8", "inDecks": "lib-a1w4r8", "topic": "About Lataamo", "title": "Palkinnot", "languages": ["fi"], "version": 1, "usedInPresentations": 2 },
    { "id": "t5m3e2", "inDecks": "lib-t5m3e2", "topic": "Team", "title": "Tiimi", "languages": ["fi", "en"], "version": 1, "usedInPresentations": 6 }
  ]
}
```

## get_template { "style": "lataamo" }
Gives the style's files, its guide, the content schema and the example content.js for the invented
client Merluma. Scene types: cover, cards, gallery, timeline, price, closing. 5 to 12 scenes.

## add_draft (any call)
```json
{
  "material": { "id": "<new id>", "state": "draft", "version": 1 },
  "look": "https://workspace.example/spaces/merluma/preview?to=...",
  "note": "Added as a draft. The person looks at it here: <look>, and publishes it in the workspace: https://workspace.example/spaces/merluma/m/<new id>"
}
```

## set_running_order (any call)
Returns the order. A library slide with no version in the deck's language comes back with
`"leftOut": "no English version yet"`.
