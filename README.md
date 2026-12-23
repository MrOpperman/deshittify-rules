# Deshitify rule registry

Static JSON registry for shared Deshitify site packs. Point the extension's **Sharing > Registry index URL** at the hosted `index.json`. The extension default is `https://raw.githubusercontent.com/MrOpperman/deshittify-rules/main/index.json`.

## Layout

- `packs/<host>.json`: one file per site, holding all shared rules for that host. File name must match the normalized host.
- `index.json`: generated list of sites and their rule descriptions. Do not edit by hand.

Site pack format:

```json
{
  "schemaVersion": 1,
  "host": "example.com",
  "description": "Promoted listings and banners",
  "rules": [
    { "description": "Sponsored listings", "ops": [{ "action": "hide", "selector": "li.listing" }] }
  ]
}
```

`host` matches the site and its subdomains. The site `description` is shown in the suggestion list; each rule `description` becomes a saved rule description. Rule descriptions must be unique within a file. `ops` uses the same validated schema as local rules.

## Add or update a site

1. Save rules in the extension and press **Share** on each to copy its pack JSON.
2. Add them under `rules` in `packs/<host>.json`.
3. Validate against the pack schema before committing (`pnpm registry:build` in the extension repo writes the index).
4. Open a PR. Review is the trust boundary: rules are data, but a hide or restyle rule can still deface or mislead a site.
