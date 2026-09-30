# Configuration

> Applies to all versions (1.21.1 NeoForge).

Chain Crafter has one **common** config: `config/chain_crafter/common.toml`, section `chainCrafter`. On a server, the server's file decides whether chains can be crafted.

| Option | Default | Range | Description |
|---|---|---|---|
| `enabled` | `true` | | Turns the Craft Chain feature on or off. When off, the button is not shown and the server ignores requests. |
| `maxChainDepth` | `16` | 1 – 64 | How many levels of sub-recipes the resolver may follow. Lower it if very deep modpack recipe trees make opening recipes slow. |
