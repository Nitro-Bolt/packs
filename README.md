# NitroBolt Extension Packs

Hosted compatibility metadata for extension galleries that do not publish a
NitroBolt-compatible `pack.json` themselves.

Each creator has a directory in `packs/` containing:

- `builder.js`: fetches or maps the creator's upstream gallery metadata.
- `pack.json`: generated output served by the website. Do not edit it manually.
  
Galleries that publish and maintain their own compatible `pack.json` are listed
in `packs/external-packs.json`. They appear on the website using their own pack
URL and do not need a compatibility builder or generated pack in this repository.

## Development

Use [pnpm](https://pnpm.io/installation) version 10.33.0 to install dependencies.

- `pnpm start`: builds the packs and starts the local site.
- `pnpm build:packs` refreshes every generated pack and the website index.


