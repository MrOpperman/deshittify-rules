# Deshitify rule registry

Static JSON registry for shared Deshitify rule packs. Point the extension's **Sharing > Registry index URL** at the hosted `index.json`. The extension default is `https://raw.githubusercontent.com/MrOpperman/deshittify-rules/main/index.json`.

## Layout

- `packs/<name>.json`: one shared rule pack per file.
- `index.json`: generated list of packs. Do not edit by hand.

Pack format:

```json
{
  "schemaVersion": 1,
  "host": "example.com",
  "description": "Sponsored listings",
  "ops": [{ "action": "hide", "selector": "li.listing" }]
}
```

`host` matches the site and its subdomains. `description` is shown in the suggestion list and becomes the saved rule description. `ops` uses the same validated schema as local rules.

## Add a pack

1. Save a rule in the extension and press **Share** on it to copy the pack JSON.
2. Add it as `packs/<name>.json`.
3. Run `pnpm registry:build` from the extension project if you have it checked out next to this registry, or validate against the same pack schema before committing.
4. Open a PR. Review is the trust boundary: rules are data, but a hide or restyle rule can still deface or mislead a site.
