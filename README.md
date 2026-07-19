# Coupon Scout - Smart Coupon Tracker

Coupon Scout is a beginner-friendly Chrome Extension project using Manifest V3. It detects coupon fields on shopping pages, shows mock coupons, applies a selected coupon, and stores the current tab session activity in `window.sessionStorage`.

## Features

- Detects the current website automatically.
- Finds common coupon or promo inputs.
- Shows available coupons for the current website.
- Applies a coupon with one click by filling the detected coupon field.
- Tracks tried coupons, success status, savings, and success rate.
- Saves session activity in `window.sessionStorage` under the `couponTracker` key.
- Clears the current session from the popup.

## Folder Structure

```text
coupon-scout/
├── manifest.json
├── popup/
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── content/
│   ├── content.js
│   ├── couponDetector.js
│   └── storage.js
├── assets/
├── utils/
│   ├── constants.js
│   └── helpers.js
└── README.md
```

## Coupon Detection

The extension looks for fields matching this selector:

```js
input[name*=coupon i],
input[name*=promo i],
input[id*=coupon i],
input[id*=promo i],
input[placeholder*=coupon i],
input[placeholder*=promo i],
input[aria-label*=coupon i],
input[aria-label*=promo i]
```

## Load the Extension

1. Open Chrome.
2. Visit `chrome://extensions`.
3. Turn on Developer mode.
4. Click Load unpacked.
5. Select the `coupon-scout` folder.

## Test Quickly

Create a local HTML file or use any page with an input like:

```html
<input name="coupon" placeholder="Enter Coupon">
```

Open the popup, click Apply on a coupon, and the input should be filled. Open DevTools on the page and run:

```js
sessionStorage.getItem("couponTracker")
```

You should see the current session's coupon activity.
