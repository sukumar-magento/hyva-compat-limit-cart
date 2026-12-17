# Mage2Expert Limit Cart Quantity – Hyvä Compatibility

Makes [Mage2Expert Limit Cart Quantity](https://magentoexpert.co.in/extensions/limit-cart.html) work on
stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, admin settings, customer group limits and validation
(add to cart, cart update, checkout and multishipping). Its storefront uses a RequireJS/jQuery component and
Luma-only cart markup, which Hyvä does not load. This module adds Hyvä (Alpine.js + Tailwind CSS) versions of
the storefront parts.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Limit Cart Quantity](https://magentoexpert.co.in/extensions/limit-cart.html)
  (`mage2expert/module-limit-cart`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-limit-cart
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's Tailwind classes are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Limit Cart Quantity**:

- "Cart Limit Reached" notice on the cart page with your minimum or maximum quantity message
- The cart page **Proceed to Checkout** button is only shown while the cart meets the limits; it updates
  when the quantities change (also after Hyvä's AJAX cart update)
- In the cart drawer the **Checkout** button is hidden while the cart breaks a limit, and a short note
  tells the customer to open the cart
- No RequireJS, jQuery or `x-magento-init` output from the module on Hyvä pages, and works with Hyvä's
  Content Security Policy (strict CSP) mode

Server-side rules are unchanged: add to cart over the maximum shows the base module's error message,
and opening the checkout with an invalid cart redirects back to the cart.

## How it works

The module registers with Hyvä's compatibility module fallback, so on Hyvä themes its templates replace the
base module's templates with the same path. A small script reads the `limitcart_eligible` flag that the base
module adds to the cart customer-data section and sets the `limitcart-ineligible` body class; CSS uses that
class to hide the checkout buttons. Layout files use Hyvä's `hyva_` prefixed layout handles, so they only
apply to Hyvä themes. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
