# Null docs

Source for [docs.null.xyz](https://docs.null.xyz): zero-spread, zero-funding synthetics on Ethereum mainnet.

This is a [Mintlify](https://mintlify.com) site. Pages are MDX with YAML frontmatter, navigation and redirects live in `docs.json`, and the brand layer lives in `style.css`. Writing rules, terminology and the diagram workflow are in [`AGENTS.md`](AGENTS.md). Read it before editing.

## Structure

| Tab | What it covers |
| --- | --- |
| Guides | The story, one idea per page (`how-null-works/`), the three products (`products/`), questions, glossary and legal notices |
| Developers | The protocol (`protocol/`), integration guides (`developers/`, `contracts/integration/`), market setup (`markets/`) and contract reference (`contracts/`) |
| Support | Troubleshooting and brand assets (`support/`) |

The contracts on `v1-contracts` `develop` are the source of truth. When prose and Solidity disagree, the Solidity wins.

## Preview locally

```bash
npm i -g mint
mint dev
```

Then open `http://localhost:3000`. Run `mint broken-links` before you push.

## Publishing

Pushing to `main` deploys to production through the Mintlify GitHub app.
