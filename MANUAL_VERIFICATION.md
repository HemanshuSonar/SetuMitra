# SetuMitra Manual QA Verification Checklist

Run this manual verification after all automated test suites have completed.

## Test Viewports

* **Desktop:** 1440 × 900
* **Mobile:** 390 × 844

## Routes to Verify

* `/`
* `/vendor/register`
* `/vendor/login`
* `/vendor/dashboard`
* `/vendor/category/dry-ingredients`
* `/vendor/cart`
* `/vendor/checkout`
* `/vendor/orders`
* `/wholesaler/login`
* `/wholesaler/dashboard`
* `/wholesaler/products`
* `/wholesaler/add-product`
* `/wholesaler/edit-product/<existing-product-id>`
* `/wholesaler/orders`
* `/wholesaler/profile`

## Verification Checklist

* Confirm there is no overlapping, clipped, or overflowing content.
* Verify responsive layouts transition correctly between desktop and mobile.
* Ensure navigation, buttons, links, drawers, and form controls are fully functional.
* Confirm all local images, icons, and static assets load successfully without missing resources or 404 errors.
* Verify cart, checkout, and order status pages display accurate totals, pricing, and labels consistently.
* Ensure floating navigation bars and mobile menus never obstruct primary actions, form fields, or important content.

## Evidence to Collect

* Capture one screenshot of every key page on both desktop and mobile viewports.
* Record additional screenshots for any UI defects, including layout issues, overflow, broken alignment, or missing assets.
* For every issue discovered, document:

  * Route (URL)
  * Viewport size
  * Steps to reproduce
  * Expected behavior
  * Actual behavior
  * Screenshot(s)
