# Changelog

## 0.4.3 — 2026-12-22

- `videoUrl`: one video for the product page's gallery, shown after the main image: a YouTube or Vimeo link, or an https link to a video file, up to 500 characters. `ProductDetail` and `AdminProduct` gain it (null without one), and `ProductInput` takes it: null removes the video.

## 0.4.2 — 2026-12-21

- A shop can hide its base currency from shoppers (the Currencies page's "Show the base currency in the currency switcher"). `StorefrontShop` gains `showsBaseCurrency`: when false, show prices converted into one of the other `currencies`, never in the base currency they arrive in. On the Admin API, `AdminShop` gains `showBaseCurrency` and `currencies->list()`'s `meta` gains `showBaseCurrency`.

## 0.4.1 — 2026-12-04

- `CartItem` gains `isPreorder`, `availableOn` and `requiresPrepayment`, and an order's items (`Order`, and order webhooks) gain `isPreorder`: which lines are pre-orders, shipped once in stock.

## 0.4.0 — 2026-12-04

- Coming soon and pre-orders. `stockStatus` takes `coming_soon` (`AdminProduct`, `ProductInput`, `VariantInput`, `setInventory()`): the product isn't out yet, and is sold only as a pre-order while it takes them. `AdminProduct`, `ProductInput` and `VariantInput` gain `availableOn` (the expected date, Y-m-d) and `allowsPreorder` (Pro and Business plans; elsewhere it must be false). On the storefront, `ProductSummary` and its variants gain `comingSoon`, `preorder` (can be pre-ordered now: paid upfront, shipped once in stock) and `availableOn`. `inStock` stays false for a pre-order.
- `AdminProduct` gains `requiresPrepayment` (paid before it ships: checkout offers no cash on delivery), and `ProductInput` documents it.
- `$admin->currencies`: list, read, add, update and remove the shop's other currencies and their exchange rates, by currency code (`AdminCurrency`). A page's `meta.baseCurrency` is the shop's own currency, which every rate is relative to. Needs a plan that includes multiple currencies (else 403 `plan_required`) and the new `currencies:read` and `currencies:write` scopes.
- Webhooks: `currency.created`, `currency.updated` (with `previousExchangeRate` and `previousIsEnabled`) and `currency.deleted`, in `WebhookEvent` and `SubscribableWebhookEvent`; endpoints need `currencies:read` to take them.
- Types regenerated from the current spec. `StorefrontShop` gains `currencies`: the base currency first, then each other one the shop offers, with its `exchangeRate`. `TaxonomyTerm` gains `image`: the term's picture URL (a category or brand image), or null.

## 0.3.0 — 2026-11-09

- Types regenerated from the current spec. `AdminProduct` gains `relatedProductIds` (the product page's applicable products) and `recommendedProductIds` (its You May Also Like picks), which `ProductInput` also takes.
- `$admin->units`: list, read, create, update and delete the units products are sold in, such as piece or kilogram (`list()` and `all()` take `search`). A unit products still use can't be deleted (422).
- `$admin->taxonomies`: `list()` the shop's taxonomies (`AdminTaxonomy`), and `terms($taxonomyId)` to list, read, create, update and delete one taxonomy's terms (`AdminTaxonomyTerm`; lists take `search` and `parentId`). Creating and updating answer `data` and `warnings` (`TaxonomyTermWriteResult`), as products do: `warnings` says why an image couldn't be stored, and is empty otherwise. `removeImage` removes the image.
- `$admin->variantOptions`: `list()` the options variable products are sold in with their values (`AdminVariantOption`), `create()` and `update()` an option (name, translations, `displayMode`), and `createValue()` and `updateValue()` its values (name, translations, swatch `color`). Each answers with the whole option. Variable products need a plan that includes them (else 403 `plan_required`).
- `$admin->variableProducts`: list (`search`), read, `create()` with 2 to 50 variants, and `addVariants()` to an existing one (`AdminVariableProduct`). Each variant's `options` is a list of `name` and `value`, and writes answer `data` and `warnings` (`VariableProductWriteResult`). Each variant is a product of its own, changed with `$admin->products`.
- `$admin->specTemplates`: list the templates a product can use (`search`, `source` `mine` or `public`, `category`), and `get()` one with its properties in their groups (`AdminSpecTemplateDetail`), to fill a product's `specs`. Needs a plan that includes them (else 403 `plan_required`).

## 0.2.0 — 2026-11-08

- **Breaking:** field names are camelCase everywhere: queries, request bodies, answers and webhook payloads (`perPage`, `updatedSince`, `cartToken`, `checkoutUrl`, `productId`, `updatedAt`, `meta.nextCursor`, `line1`, the envelope's `createdAt`). `all()` follows `meta.nextCursor`, and `addItem()`, `wishlist->add()` and `setMembership()` send `productId` and `wholesaleMembershipId`. The OAuth token answers keep the standard's snake_case (`access_token`, `refresh_token`, `expires_in`, `token_type`, and the app answer's `api_key`); error codes, event types and enum values are unchanged.
- **Breaking:** the product query's `category` is now `taxonomy` (term ids from any classification), with `minPrice`, `maxPrice`, `inStock` and `perPage`.
- **Breaking:** `$storefront->categories()` is gone, with the API's `/categories`. `$storefront->taxonomies->list()` lists the shop's classifications (`Taxonomy`, without terms), and `$storefront->taxonomies->terms($slug)` reads one classification's terms as a tree (`TaxonomyTerm`). The `CategoryType` and `CategoryTerm` types are removed.

## 0.1.0 — unreleased

- First release: `StorefrontClient` and `CartSession` for the Storefront API, `AdminClient` for the Admin API.
- Sends requests with Guzzle 7.15.2+ or 8.0.3+ (30-second request and 10-second connection timeouts by default), or with any PSR-18 client passed in `HttpOptions`.
- Writes carry an `Idempotency-Key`, kept across retries after 429 and 503 answers and network errors. A retry that finds the first attempt still running waits for it.
- Cursor iteration with `all()`, coded errors (`IntegrationApiException`), PKCE helpers, and webhook signature checks (`Webhooks::verifySignature`, which throws on an empty secret).
- Answer shapes as PHPStan types generated from the OpenAPI file (`Schemas`).
- Supports PHP 8.2 and later.
