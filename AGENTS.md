# Documentation project instructions

## About this project

- Mintlify docs site for Null V1 on Ethereum
- Pages are MDX with YAML frontmatter
- Configuration lives in `docs.json`; the brand layer lives in `style.css`
- Three nav tabs: **Guides** (product), **Developers** (protocol and contracts), and **Support**

## How the docs explain Null

Guides follow the product overview: one idea per page, explained so a first-time reader understands it. Say each thing once, on the page that owns it, and link to it from everywhere else. "How Null works" walks up the layers, bottom to top, and every page ends with a "Next" link to the following one. Sidebar titles are short statements, so reading the sidebar alone tells the story.

1. **Null is two layers** (`how-null-works/null-is-two-layers`): the two-layer map and where each product sits.
2. **USDC becomes USDCn** (`how-null-works/usdc-becomes-usdcn`): layer 1. USDC becomes USDCn, which earns interest and backs everything.
3. **USDCn backs two pools** (`how-null-works/usdcn-backs-two-pools`): layer 2. Each market holds USDCn in one pot with a Receiver side and a Payer side. The Receiver token is a synthetic.
4. **What it costs** and **What can go wrong**.

Then the three products, which own the detail: **Save** (hold USDCn), **Invest** (buy the synthetic) and **Make** (the Payer side). Explain Payer economics as one line, on Make only: `Payer P&L = interest + fees − what Receivers make on the price`, where fees are the fee on every Buy on Invest and every Sell on Make. Don't list the products that cause them.

There is no Trade product and no Morpho leverage layer in these docs.

## Terminology

- **Receiver** / **Payer**: the two sides of a market pot on `NullMidna`. The Receiver holds the **NullToken**. The Payer holds the **payer token**.
- **NullToken**: ERC-20 named `<baseName>` with symbol `<baseSymbol>n` (for example `ETHn`). 18 decimals. One whole token is one unit of the asset. Its address is the market id.
- **Payer token**: ERC-20 named `<baseName> Payer <n>` with symbol `<baseSymbol>p<n>` (for example `ETHp1`). Decimals are collateral decimals plus 6. Replaced when a supply covers a short pot.
- **Synthetic**: a NullToken named after its asset. The worked example is ETHn. The live list is `/trade` in the app (the market list route, not a Trade product).
- **Payer**: owns the residual of the pot after the Receivers' claim. Short scale is `R / P`. Do not describe that scale as a leverage setting.
- **USDCn**: the share of the **Null Collateral Vault**, a curated Morpho Vault V2 over USDC. It is the collateral in every market and its interest pays the Payers.
- **Market identity**: `(collateral, oracle)`. Check `midna.marketOf(collateral, oracle) == id`.
- **Funding**: the vault yield on the whole pot, which Payers own because they own the residual. There is no funding-rate contract. In Guides, explain it as interest first, then name it funding. The indexer column `fundingRate` is the collateral-vault APR.
- **Buy / Sell**: app words for ticket entry and exit. Use those words in Guides. On Invest they act on the Receiver side, on Make on the Payer side. Write "a **Buy** on Invest" and "a **Sell** on Make".
- **Make**: the app tab for the Payer side. It lists Payer markets and Payer positions only, and tracks the **Share price** (the USD value of one payer token), not the asset's price. The rate on Make is the return on Payer capital divided by `R / P`: the vault rate on the whole pot plus trading fees from the last 7 days, per 1x of short. `products/make` is the one page for Payers.
- **commit / settle / refund**: onchain ticket lifecycle. Pin is commit timestamp plus 12 seconds. Window is 1 hour.
- **deposit / redeem / mint / withdraw**: ticket kinds, named as on an ERC-4626. The tokens themselves are plain ERC-20s, not ERC-4626 vaults.
- **Add money / Withdraw**: Save, through `NullRouter.deposit` / `redeem`.
- **Accounting**: the claim is `ceil(units × price)`, read from the pot. There is no settlement transaction.
- **Fees**: set by the market's Fee Rate Manager. Only Receiver entry and Payer exit pay. Fees stay in the pot. Reference model `NullPotentialFrm`: `Phi = k · R⁴ / (4 · P³)` with `k = 5` bps.
- **Circuit breaker / pool ratio cap / protocol fees**: none on Midna.
- Mainnet addresses stay unpublished. Sepolia addresses for the current stack belong on [Deployments](/developers/deployments).
- Prefer **contracts-first**. Do not document a published Null SDK or partner trading API unless one ships.
- Contract source of truth is `v1-contracts` code on `develop` / `potential-frm` (`NullMidna`, `NullRouter`, `NullPotentialFrm`). Prefer the Solidity over older prose in `v1-contracts/docs` when they disagree. No depositor allow-list and no deposit pause.

## Style preferences

- Plain words a first-time reader understands. Short sentences. One idea per sentence.
- Active voice, second person ("you")
- No em dashes. Use a period, comma, colon, or parentheses.
- Sentence case for headings. No all-caps labels, no numbered section headings.
- Lists of things are tables (rendered as hairline rows), not cards or tinted boxes.
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Prefer `viem` snippets in developer guides; Solidity for contract surfaces

## Brand

- Palette: soft sage `#DFE4DA` and green `#23412E` lead; warm black `#26241D` and white `#FCFCFC` for contrast; terracotta `#97533B`, fjord blue `#618AA1` and sand `#D4B16B` as accents.
- Type: Newsreader for the page title only. Lato for everything else, headings included.
- The logo only appears green on sage, sage on green, warm black on white or white on warm black.

## Diagrams

- Diagrams are drawn in Figma (Null Design file, "Docs diagrams – v1-docs" board) and exported as SVG with outlined text into `images/`. Not ASCII art or Mermaid.
- Ship every diagram as a pair: `name.svg` on a sage `#DFE4DA` panel for light mode, and `name-dark.svg` on warm black `#26241D` for dark mode (green and warm black swap to sage, white fills to warm black; terracotta, fjord blue and sand stay). Embed both in one `<Frame>` with `className="block dark:hidden"` and `className="hidden dark:block"`.
- Visual language: circles, not boxes. Receiver = solid green circle; Payer = terracotta outline; vaults carry the Null mark (sage on green, or green on sage with a green outline). Grey lines show structure.
- Include `role="img"`, `aria-label`, and `<title>` in every SVG, and a full `alt` on the `<img>`.
- Current set still referenced: `null-stack`, `price-move`. Removed Morpho-era diagrams. New Midna architecture and ticket-flow diagrams still need drawing in Figma.

## Content boundaries

- Guides: what Null is, the two layers, the Collateral Vault, one pot with two sides, fees, risks, the three products (Save, Invest, Make), questions, glossary, and legal
- Developers: protocol mechanics, tickets, integration, market setup, deployments, contract reference
- Support: troubleshooting and brand assets
- Audits live once, under Developers → Protocol. Guides say "audited by Nethermind" and link there for scope. NM-1028 does not cover Midna.
- Do not invent SDK packages, API keys, webhooks, order books, or mainnet addresses
- Do not document removed behavior: Morpho leverage / Trade, lending vaults, USDCns, lentXr, depositor allow-lists, deposit pause, settlement-before-trade, circuit breaker, pool ratio cap, `setFees`, `protocolFees`, yield-share funding-rate model, or a price-oracle vendor other than Chainlink Data Streams

## URLs

- Every Guides page's URL is its title, slugified, under `how-null-works/` for the How Null works section. When a title changes, move the file to match and add a redirect from the old path in `docs.json`.
