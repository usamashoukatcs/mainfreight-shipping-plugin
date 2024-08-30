# Mainfreight Shipping for WooCommerce

A WooCommerce shipping method that gets live freight rates from the Mainfreight Transport API (New Zealand) at checkout, based on each product's weight and volume.

## Features

- A shipping method that you add per shipping zone, with its own settings for each zone.
- Live rate requests to the Mainfreight Rate API, using the cart's units, weight and volume and the origin and destination addresses.
- A **Volume (m³)** field on products. Products without a weight or volume use the default values from the settings.
- A required **Suburb** field at checkout for billing and shipping, saved on the order.
- Checkout totals refresh after address fields change.
- Debug mode: when it's on, only shop managers and admins see the method.

## Requirements

WordPress with WooCommerce, PHP 7.4 or newer, and a Mainfreight account with API access.

## Structure

```
mainfreight-shipping-method.php      plugin header, constants and hooks
includes/class-mainfreight-shipping.php   shipping method: settings, rate request, availability
functions.php                         checkout suburb field, product volume field, package data
scripts/script.js                     refreshes checkout when the address changes
```

## Setup

1. Copy the folder to `wp-content/plugins/` and activate **Mainfreight Shipping Method**.
2. In **WooCommerce → Settings → Shipping**, add **Mainfreight Shipping Method** to a zone.
3. Enter the API key, account code, origin suburb, city and postcode, and the default weight and volume.
4. Set the weight and **Volume (m³)** on each product (Product data → Shipping).

## Security

- Settings and product fields are saved through WooCommerce's own handlers, which check the nonce and the user's capability. All input is sanitised.
- The product volume must be a non-negative number. Other values are not saved.
- The API key is entered in a password field and only sent to the Mainfreight API over HTTPS.
- Customers only see a generic error. API failures (network errors, non-200 responses, invalid values) go to the WooCommerce log, and no rate is offered.
- PHP files exit if they're opened directly instead of through WordPress.
- Order fields use the WooCommerce order API, so they work with High-Performance Order Storage.

## Limitations and future work

- New Zealand only (`region=NZ`, `countryCode=NZ`), with service level `M2H` hard-coded.
- No caching of rates, so each checkout refresh makes a new API call.
- Each cart line is sent as one freight item. There's no box packing.
- No automated tests.
