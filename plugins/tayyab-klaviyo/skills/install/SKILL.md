---
name: install
description: Finish setting up the Klaviyo plugin after install. Use in the setup chat, or when the Klaviyo onsite script or the Klaviyo module (`lib/klaviyo.ts`) this plugin expects is missing from the project.
---

# Klaviyo setup

Goal: the site loads Klaviyo's onsite script once from the root layout, the project has one Klaviyo module that every later feature calls, and one test signup has reached the list the user chose. Rely on your general knowledge of the Next.js App Router; this skill records the Klaviyo facts and the project conventions.

## 1. Connect

Call `get_account_details`. If the Klaviyo connector tools are missing from your tool catalog, ask the user to open project settings > Connectors, connect Klaviyo there, and tell you when it is done. Connecting needs a Klaviyo user with the Owner, Admin or Manager role; if the sign-in is refused, say so and name those roles.

Done when `get_account_details` returns the account. Tell the user the account name so they can confirm it is the right one.

## 2. Confirm the public key

Read the public key from the project env, under the name in Reference. It is six letters or digits.

- Empty: ask the user to fill the Public API key (Site ID) field in this plugin's settings, and say where the key lives: in Klaviyo, account name (bottom left) > Settings > API keys, labelled Public API Key or Site ID. Continue when the env holds a value.
- Set, and the account details carry the account's public API key: the two must be equal. If they differ, the field holds another account's key. Tell the user both values and ask them to correct the field or reconnect the right account.
- Set, and the account details carry no public key: show the user the env value and ask them to confirm it matches Settings > API keys.

Done when the env value is confirmed for the connected account.

## 3. Choose the signup list

Call `get_lists`. One list: confirm it with the user by name. Several: ask which one receives site signups. None, or none fits: offer to create one with `create_list` under a name the user approves, and create it only after they agree.

Call `get_list` for the chosen list and read its opt-in process: single or double.

Done when you hold the list ID, its name and its opt-in process.

## 4. Create the Klaviyo module

Create `lib/klaviyo.ts`, or the same file under the directory where the project keeps its shared modules. It is the only file that reads the env var and the only file that touches `window.klaviyo`. It exports:

- `KLAVIYO_PUBLIC_KEY`: the env value or an empty string. Write each env name from Reference as a literal `process.env.<NAME>` access, because Next.js inlines only literal accesses into browser code.
- `KLAVIYO_SIGNUP_LIST_ID`: the list ID from step 3, as a string literal. List IDs are public.
- `KLAVIYO_OBJECT_SNIPPET`: the snippet in Reference, as a string, byte for byte.
- `klaviyoIdentify(properties)` and `klaviyoTrack(event, properties)`: each returns at once on the server or when `KLAVIYO_PUBLIC_KEY` is empty, and otherwise calls `window.klaviyo.identify` or `window.klaviyo.track` with the same arguments.

Done when the module exists with these five exports and the project type-checks.

## 5. Load the onsite script in the root layout

In the root layout (`app/layout.tsx`), inside `<body>`, render the two scripts below only when `KLAVIYO_PUBLIC_KEY` is set. The inline snippet creates `window.klaviyo` during HTML parsing, so calls made before `klaviyo.js` arrives are queued instead of lost.

```tsx
{KLAVIYO_PUBLIC_KEY ? (
  <>
    <script dangerouslySetInnerHTML={{ __html: KLAVIYO_OBJECT_SNIPPET }} />
    <Script
      id="klaviyo-onsite"
      src={`https://static.klaviyo.com/onsite/js/${KLAVIYO_PUBLIC_KEY}/klaviyo.js`}
      strategy="afterInteractive"
    />
  </>
) : null}
```

`Script` is `next/script`. If the project gates its marketing scripts behind a cookie consent banner, gate these two the same way.

Done when `static.klaviyo.com/onsite/js` appears in exactly one source file, the root layout, and the preview loads with no new build or console error.

## 6. Verify one test signup

Ask the user where the first signup form goes; the site footer is the default. Then follow this plugin's `signup-forms` skill from its step 1 through its Verify step, with the list from step 3.

Done when that skill's Verify step has found the user's test profile in the chosen list.

## 7. Report

Tell the user in a few lines: the connected account, the list signups go to and its opt-in process, where the form sits, and that the onsite script is live. Offer the next step: tracking product views, cart adds and checkout starts.

## Reference

### Env var

`NEXT_PUBLIC_PLUGIN_TAYYAB_KLAVIYO__SITE_ID`. A project that installed the plugin from an uploaded zip gets `NEXT_PUBLIC_PLUGIN_SHOP_TAYYAB_KLAVIYO__SITE_ID` instead. The project's `example.env` shows which one exists. In the module, read the first and fall back to the second.

### Klaviyo object snippet

Copy this one line unchanged into `KLAVIYO_OBJECT_SNIPPET`. It is Klaviyo's official loader for the `klaviyo` object.

```js
!function(){if(!window.klaviyo){window._klOnsite=window._klOnsite||[];try{window.klaviyo=new Proxy({},{get:function(n,i){return"push"===i?function(){var n;(n=window._klOnsite).push.apply(n,arguments)}:function(){for(var n=arguments.length,o=new Array(n),w=0;w<n;w++)o[w]=arguments[w];var t="function"==typeof o[o.length-1]?o.pop():void 0,e=new Promise((function(n){window._klOnsite.push([i].concat(o,[function(i){t&&t(i),n(i)}]))}));return e}}})}catch(n){window.klaviyo=window.klaviyo||[],window.klaviyo.push=function(){var n;(n=window._klOnsite).push.apply(n,arguments)}}}}();
```

### Gotchas

- Klaviyo has no test environment. Signups and events from the preview land in the live Klaviyo account, so test with an address the user owns and tell them the test profile stays in Klaviyo until they delete it there. This plugin has no delete tool.
- An ad blocker blocks `static.klaviyo.com`. When the script is in the page and nothing reaches Klaviyo, ask the user to test with the blocker off before you change code.
- The connector allows reads plus `create_list`. Campaigns, flows and deletes are outside this plugin; when the user asks for one, say it is done in Klaviyo.
- Collect the public key through the plugin's settings field only. The user never needs to paste a key into the chat, and a private key (`pk_...`) is never needed.
