---
name: signup-forms
description: Klaviyo signup forms on the site. Use when the user asks for a newsletter signup, email capture, subscribe box, popup or waitlist form that feeds a Klaviyo list; asks to embed a form they built in Klaviyo; or reports that signups are not reaching Klaviyo.
---

# Klaviyo signup forms

Goal: a form on the page the user named subscribes a visitor to a Klaviyo list, and one test submission is confirmed in that list. The Klaviyo module (`lib/klaviyo.ts`) and the onsite script in the root layout must exist first; if either is missing, follow this plugin's `install` skill, then return here.

## 1. Choose the form type

Take the type from the request when it says so. Otherwise ask one question: a form designed in Klaviyo, or a native form in the site's own design?

- **Klaviyo-built**: the user designs and edits it in Klaviyo's form editor. It can be an embed, a popup or a flyout.
- **Native**: it lives in the project code and matches the site's components.

Done when the type is fixed.

## 2. Choose the list

- Native form: use `KLAVIYO_SIGNUP_LIST_ID` from the Klaviyo module. When the user names another list, find it with `get_lists` and confirm it by name. When no list fits, offer `create_list` under a name the user approves and create it only after they agree.
- Klaviyo-built form: its list is set inside the form in Klaviyo. Ask the user which list the form feeds and find that list with `get_lists`.

Call `get_list` for the list and read its opt-in process.

Done when you hold the list ID, its name and whether it is single or double opt-in.

## 3. Add the form

Follow the branch for the type from step 1.

### Klaviyo-built

1. Find the form with `get_forms` and match it by the name the user gives. Read it with `get_form`, and its current version with `get_form_version`, for the form ID, its status and its form type.
2. A draft form shows nowhere. Ask the user to publish it in Klaviyo, and continue when `get_form` shows it published.
3. Embed type: render one element with the class `klaviyo-form-<FORM_ID>` at the spot the user named, written as `<div className="klaviyo-form-<FORM_ID>" />`. The onsite script fills it. Give the wrapper a minimum height so the page holds its layout while the form loads.
4. Popup or flyout type: add no code. The onsite script shows it by the targeting rules set in Klaviyo. Tell the user that, and that display rules are edited in Klaviyo.

Done when an embed form's element exists in exactly one place in the project, or the user has seen the popup or flyout appear in the preview.

### Native

1. Build a client component from the project's own form components: an email input with `type="email"` and `required`, a submit button, and visible idle, submitting, success and error states. Add a hidden honeypot input and drop any submission that fills it.
2. Under the field, put one line of consent text saying the visitor agrees to receive marketing email. Ask the user for their wording, and link the privacy policy when the site has one.
   Headline and body copy state only what the user confirms: a discount, a gift or a subscriber count appears only when the user names it and it exists in the shop. Without one, the copy says what subscribers receive.
3. On submit, send the subscription request in Reference from the browser. On status 202, show the success state and call `klaviyoIdentify({ email })` so later events attach to this visitor. On any other status, show the error state and log the status.
4. Render nothing when `KLAVIYO_PUBLIC_KEY` is empty.

Done when the component renders at the spot the user named and the project type-checks.

## 4. Verify

1. Ask the user to submit the form in the preview with an email address they own, and to tell you the address. On a double opt-in list, ask them to click the link in Klaviyo's confirmation email first; the profile joins the list only after that click.
2. Look up that one address: find the profile with `get_profiles` filtered to the email, then check the list with `get_profiles_for_list` filtered to the same email. Read each tool's input shape before the first call. Read no other profiles.
3. Klaviyo can take up to a minute to show a new profile. When the profile is absent, wait 20 seconds and look again, three times at most.

Done when the profile is in the list. Tell the user the address arrived and in which list. If it is still absent after the third look, work through Troubleshooting and report what you found.

## Reference

### Subscription request

Send it from browser code only. Klaviyo documents its client endpoints for browser use with the public key.

```
POST https://a.klaviyo.com/client/subscriptions?company_id=<KLAVIYO_PUBLIC_KEY>
content-type: application/vnd.api+json
revision: 2026-10-15

{
  "data": {
    "type": "subscription",
    "attributes": {
      "custom_source": "<where the form sits, for example Footer signup form>",
      "profile": {
        "data": { "type": "profile", "attributes": { "email": "<visitor email>" } }
      }
    },
    "relationships": {
      "list": { "data": { "type": "list", "id": "<list ID>" } }
    }
  }
}
```

Success is status 202 with an empty body. With no `subscriptions` object the profile is subscribed to email marketing, which is what a newsletter form wants. Add `first_name` or `last_name` beside `email` only when the form collects them.

### Troubleshooting

- **A 4xx status from the request**: read the error body. The usual causes are a wrong list ID or public key; compare the list ID with `get_list` and the key with `get_account_details`.
- **Status 202, profile missing from the list**: the list is double opt-in and the confirmation link was not clicked, or the address was already suppressed or unsubscribed in Klaviyo. Check the profile with `get_profile`.
- **No request leaves the browser**: an ad blocker is blocking Klaviyo. Ask the user to test with it off.
- **Embed form renders on a full page load but not after an in-site link**: the element probably arrived after the onsite script scanned the page. Tell the user and offer a native form for that spot.
- **Klaviyo-built form never appears**: the form is a draft, its targeting excludes the page or device, or the form belongs to another Klaviyo account than the public key.
- **A 4xx that names the revision**: Klaviyo retired the `revision` date. Tell the user, and ask them to confirm the current revision date from Klaviyo's API reference for Create Client Subscription before you change it.
