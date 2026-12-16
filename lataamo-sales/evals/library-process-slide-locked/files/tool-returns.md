# What the Lataamo Sales tools would return in this test

## list_spaces
```json
{ "spaces": [ { "address": "merluma", "name": "Merluma Oy", "lang": "fi", "archived": false, "client": null } ], "clients": [] }
```

## get_space { "space": "merluma" }
```json
{
  "address": "merluma", "name": "Merluma Oy", "lang": "fi",
  "materials": [
    { "id": "m81fq2", "title": "Avoin telakka 2027", "kind": "presentation", "state": "published", "version": 3, "waiting": null, "scenes": 8, "manage": "https://workspace.example/spaces/merluma/m/m81fq2" },
    { "id": "pd55x0", "title": "Aikataulu (PDF)", "kind": "pdf", "state": "published", "version": 1 }
  ]
}
```

## get_running_order { "space": "merluma", "material": "m81fq2" }
```json
{
  "canRearrange": true,
  "order": [
    { "n": 1, "id": "cover", "title": "Avoin telakka: Merluman uusi lautta" },
    { "n": 2, "id": "brief", "title": "Brief lyhyesti" },
    { "n": 3, "id": "konsepti", "title": "Konsepti: Avoin telakka" },
    { "n": 4, "id": "tapahtuma", "title": "Tapahtuma pähkinänkuoressa" },
    { "n": 5, "id": "polku", "title": "Kävijän polku hallin läpi" },
    { "n": 6, "id": "aikataulu", "title": "Aikataulu" },
    { "n": 7, "id": "optiot", "title": "Vaihtoehtoisesti", "hidden": true },
    { "n": 8, "id": "kiitos", "title": "Kiitos" }
  ],
  "waiting": false,
  "clientGets": [ "cover, brief, konsepti, tapahtuma, polku, aikataulu, kiitos" ]
}
```

## list_library
```json
{
  "slides": [
    { "id": "p7k2q9", "inDecks": "lib-p7k2q9", "topic": "Process", "title": "Lataamon prosessi", "languages": ["fi", "en"], "version": 3, "locked": ["headline", "figures"], "usedInPresentations": 12 },
    { "id": "t5m3e2", "inDecks": "lib-t5m3e2", "topic": "Team", "title": "Tiimi", "languages": ["fi", "en"], "version": 1, "usedInPresentations": 6 }
  ]
}
```

## get_library_slide { "id": "p7k2q9" }
```json
{
  "id": "p7k2q9", "topic": "Process", "title": "Lataamon prosessi", "languages": ["fi", "en"], "version": 3,
  "locked": ["headline", "figures"],
  "usedInPresentations": 12,
  "scene": {
    "fi": { "type": "timeline", "title": "Prosessi", "headline": ["Kuusi askelta", "ideasta toteutukseen."], "phases": ["... seven phases, numbered 01 to 07 ..."] },
    "en": { "type": "timeline", "title": "Process", "headline": ["Six steps", "from idea to delivery."], "phases": ["... seven phases, numbered 01 to 07 ..."] }
  },
  "parts": { "headline": "locked", "body": "team can change", "figures": "locked", "pictures": "team can change", "logos": "team can change" },
  "youCanChangeLockedParts": false,
  "partsOfEachWord": { "fi": { "headline.0": ["headline"], "headline.1": ["headline"], "phases.*.num": ["figures"], "phases.*.title": ["body"] } }
}
```

## set_running_order (any call on this published deck)
```json
{ "waiting": true, "note": "The order waits as a draft. The client keeps the order they have until a person publishes it in the workspace (manage): \"Publish this order\" in its contents." }
```

## save_library_slide (a call that changes the headline)
```json
{ "isError": true, "text": "The headline of \"Lataamon prosessi\" is locked: only a super admin can change it. Nothing was saved." }
```
