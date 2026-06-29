# Namoza Developer Assignment

Deliverables for the OrthoNow developer assignment.

## Files

- `task-1-gtm-schema.md` - GTM event schema, booking funnel tracking plan, dataLayer JSON, and Google Ads conversion recommendation.
- `index.html` - Single-file consultation landing page using HTML, CSS, and vanilla JavaScript.
- `task-3-integration-design.md` - 300-400 word integration architecture answer for HubSpot, Karix WhatsApp, and Google Ads.

## Landing Page Demo

Open `index.html` in a browser. Submit the form, then inspect:

```js
window.dataLayer
```

The form submit pushes `consultation_form_submitted` only after validation succeeds and swaps the form into a thank-you state without reloading the page.

## PageSpeed

The page is self-contained, has no external network dependencies, uses inline critical CSS, and avoids render-blocking assets. Run PageSpeed Insights or Lighthouse against the hosted page and add the resulting mobile screenshot to the repo before submission.
