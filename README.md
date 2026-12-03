# APEXXTECH Rive MCP

Connect an MCP client to the APEXXTECH storefront to find Rive animation packs, compare license tiers, and open checkout for the buyer.

## Connect

| Setting | Value |
| --- | --- |
| Server | APEXXTECH Rive Storefront |
| Transport | Streamable HTTP |
| URL | `https://www.apexxtech.io/api/mcp` |

Add that URL as a remote server in your MCP client's settings. Catalog browsing is available without an account. [Storefront](https://www.apexxtech.io/products) · [Catalog JSON](https://www.apexxtech.io/api/catalog.json)

## Find and buy a pack

1. Call `search_assets` with a query such as `command palette` and an optional palette such as `cobalt`. Use `list_products` and `get_product` to check the available packs, prices, and license tiers.
2. With the buyer's approval, call `create_checkout` with the selected SKU, license tier, and buyer email. Open the returned checkout URL for the buyer to review and complete payment through Greep.
3. For an order your client created, keep the order token private and use it with `get_order_status`. After payment, use the authorized access token with `download_release` to request a short-lived link for a SKU covered by the license.

## Registry manifest

[`server.json`](server.json) defines the remote listing for `io.github.emiliocharles/apexxtech-rive`. The repository holds the listing and client guide. Product assets are delivered through the licensed storefront download flow.

Maintainers can publish the manifest from this directory after authorizing the corresponding GitHub account. [MCP Registry authentication guide](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx)
