---
name: onsite-tracking
description: Klaviyo onsite event tracking. Use when the user asks to track product views, add to cart or checkout starts in Klaviyo; wants data for abandoned cart or browse abandonment flows; asks to identify visitors by email; or reports that events are missing in Klaviyo.
---

# Klaviyo onsite tracking

Goal: the site identifies a visitor when they give an email and sends Klaviyo's three standard onsite events, Viewed Product, Added to Cart and Started Checkout, each from one place in the code, and all three are confirmed in Klaviyo for one test visitor. The Klaviyo module (`lib/klaviyo.ts`) and the onsite script in the root layout must exist first; if either is missing, follow this plugin's `install` skill, then return here.

## 1. Map the touchpoints

Find these four in the project and write down the file and function of each:

- the product detail page;
- the add-to-cart action;
- the checkout start: the first render of the checkout page when the project has its own checkout, otherwise the click or redirect that hands the visitor to the hosted checkout;
- every place a visitor submits an email: signup forms, login, account and checkout fields the project owns.

Done when each of the four has a file and function, or is recorded as absent from this project. Tell the user about each absent one, because its event cannot be sent.

## 2. Identify the visitor

At each email touchpoint, call `klaviyoIdentify({ email })` after the submission succeeds. Add `first_name` and `last_name` only when that form collected them. When the project has customer login, also identify with the account email once the session loads.

Done when every email touchpoint from step 1 calls `klaviyoIdentify`.

## 3. Send the three events

Build each payload from the project's own product and cart data, in the shapes in Reference. All calls go through the Klaviyo module.

1. **Viewed Product**: in a client component on the product page, call `klaviyoTrack('Viewed Product', item)` once per product ID per page view. Guard it with a ref, because development mode runs effects twice. Add a `klaviyoTrackViewedItem(item)` helper to the module, built like the other helpers around `window.klaviyo.trackViewedItem`, and call it beside the event; it feeds Klaviyo's recently viewed product feed.
2. **Added to Cart**: in the add-to-cart action, after the cart update succeeds, call `klaviyoTrack('Added to Cart', payload)` with the item just added and the whole cart as it now stands.
3. **Started Checkout**: at the checkout start, call `klaviyoTrack('Started Checkout', payload)` once per start. Opening a cart drawer or the cart page is not a checkout start.

Done when each event name appears in exactly one call in the project and the project type-checks.

## 4. Verify

1. Ask the user to do this in the preview, in order, with any ad blocker off: submit an email address they own in a signup form, open a product, add it to the cart, start checkout. Ask for the address they used.
2. Find the profile with `get_profiles` filtered to that email. Find the three metrics by name with `get_metrics`; a metric exists only after its first event. Then read that profile's recent events with `get_events`. Read each tool's input shape before the first call. Read no other profiles.
3. Klaviyo can take up to a minute to show an event. When one is absent, wait 20 seconds and look again, three times at most.

Done when all three events are on the test profile with the properties from Reference. Tell the user which arrived. For one that did not, work through Gotchas and report what you found.

## Reference

### Payload rules

- Prices and `$value` are numbers in the shop's currency, never strings.
- URLs are absolute.
- Leave out a property the project has no data for. Send no placeholder values.
- Property names are case-sensitive and must match the tables, because Klaviyo's flow and segment filters key on them.

### Viewed Product

`ProductName`, `ProductID`, `SKU`, `Categories` (array), `ImageURL`, `URL`, `Brand`, `Price`, `CompareAtPrice`.

The `trackViewedItem` item uses other names for the same data: `Title`, `ItemId`, `Categories`, `ImageUrl`, `Url`, and `Metadata` holding `Brand`, `Price` and `CompareAtPrice`.

### Added to Cart

- `$value`: the cart total after the add.
- The added item: `AddedItemProductName`, `AddedItemProductID`, `AddedItemSKU`, `AddedItemCategories` (array), `AddedItemImageURL`, `AddedItemURL`, `AddedItemPrice`, `AddedItemQuantity`.
- The cart: `ItemNames` (array of product names), `CheckoutURL`, and `Items`.

### Started Checkout

- `$event_id`: the cart ID, an underscore, and the Unix time in seconds. It lets one cart start checkout again after the visitor adds items.
- `$value`: the cart total.
- `ItemNames` (array), `CheckoutURL`, `Categories` (array, every category in the cart), and `Items`.

### Items

Each element of `Items`: `ProductID`, `SKU`, `ProductName`, `Quantity`, `ItemPrice`, `RowTotal`, `ProductURL`, `ImageURL`, `ProductCategories` (array).

### Gotchas

- Klaviyo records onsite events for identified visitors. A visitor who has given no email on this browser produces nothing you can look up, so the test always starts with the signup.
- An ad blocker blocks `static.klaviyo.com` and every event with it.
- Events from the preview land in the live Klaviyo account. Tell the user the test events stay on the test profile.
- Abandoned cart and browse abandonment flows are built in Klaviyo and trigger on Added to Cart, Started Checkout and Viewed Product. They need no list and no custom event: when the user asks to save abandoned carts, these three events are the answer, and the flow is set up in Klaviyo.
- A list subscription records marketing consent. Subscribe a visitor only from a form where they chose to subscribe; tracking code identifies and tracks, and never subscribes.
- Order events such as Placed Order are sent from a server with a private key. They are outside this plugin; say so when the user asks for them.
- When the project gates marketing scripts behind a cookie consent banner, the events follow the same gate as the onsite script.
