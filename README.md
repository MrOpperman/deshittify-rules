# Deshitify rule registry

Static JSON registry for shared Deshitify site packs. Point the extension's **Sharing > Registry index URL** at the hosted `index.json`. The extension default is `https://raw.githubusercontent.com/MrOpperman/deshittify-rules/main/index.json`.

## Layout

- `packs/<host>/<slug>.json`: one pack per file. A host can have multiple packs, each with its own description. File name is a lowercase slug, e.g. `packs/marktplaats.nl/blocking-hidden-ads.json`.
- `index.json`: generated list of packs. Do not edit by hand.

Pack format:

```json
{
  "schemaVersion": 1,
  "host": "example.com",
  "description": "Blocking hidden ads",
  "rules": [
    { "description": "Sponsored listings", "ops": [{ "action": "hide", "selector": "li.listing" }] }
  ]
}
```

`host` matches the site and its subdomains. The pack `description` names the pack in the suggestion list; each rule `description` becomes a saved rule description. Rule descriptions must be unique within a pack, and pack descriptions must be unique per host. `ops` uses the same validated schema as local rules.

## Add or update a pack

1. Save rules in the extension and press **Share** on each to copy its pack JSON.
2. Add them under `rules` in `packs/<host>/<slug>.json`, or update an existing pack for that host.
3. Validate against the pack schema before committing (`pnpm registry:build` in the extension repo writes the index).
4. Open a PR. Review is the trust boundary: rules are data, but a hide or restyle rule can still deface or mislead a site.

The extension's **Create PR** button asks for a pack description and opens a PR here with the new or updated pack directly.
