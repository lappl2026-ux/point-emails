# Point email code

Every live email template for thepoint.ng, by platform. The code here should match what's pasted into each platform. When something changes, update it here first, then paste it into the platform.

Last updated: 24 Dec 2026

## Shopify notifications (`shopify/notifications/`)
Paste into Settings → Notifications → [notification] → Edit code. Liquid.

| File | Notification |
|---|---|
| order-confirmation | Order confirmation |
| draft-order-invoice | Draft order invoice: individual orders, paid online at checkout |
| draft-order-invoice-bank-transfer | Draft order invoice: bulk or high-value orders paid by bank transfer. Shopify has one draft order invoice template, so paste in whichever version fits the draft order before you send it |
| order-invoice | Order invoice |
| order-edited | Order edited |
| order-canceled | Order canceled |
| order-payment-receipt | Order payment receipt |
| order-refund | Order refund |
| order-link | Order link |
| payment-request | Payment request (fulfillment invoice) |
| payment-reminder | Payment reminder |
| payment-error | Payment error |
| pending-payment-error | Pending payment error |
| pending-payment-success | Pending payment success |
| shipping-confirmation | Shipping confirmation |
| shipping-update | Shipping update |
| out-for-delivery | Out for delivery |
| delivered | Delivered |
| return-requested | Return / cancellation request sent |
| return-approved | Return approved |
| return-created | Return created (label ready) |
| return-declined | Return declined |
| cancellation-declined | Cancellation request declined |
| gift-card | Gift card created |
| gift-card-receipt | Gift card receipt |
| account-invite | Customer account invite |
| account-welcome | Customer account welcome |
| password-reset | Customer password reset |
| payment-method-request | Customer payment method update request |
| email-change-confirmation | Customer email address changed |

## Klaviyo flows (`klaviyo/`)
Paste into the flow email's HTML editor. Klaviyo adds UTMs automatically (source Klaviyo, medium email, campaign = flow name, content = message name), so no UTMs are hardcoded.

| Folder | Flow |
|---|---|
| site-abandonment | Flow01_SiteAbandonment |
| browse-abandonment | Flow02_BrowseAbandonment (emails 1 and 2) |
| cart-abandonment | Flow03_AbandonedCart (emails 1 and 2) |
| checkout-abandonment | Flow04_AbandonedCheckout (emails 1 and 2) |
| back-in-stock | BackInStock (emails 1 and 2) |
| delivery-failed | Flow05_DeliveryFailed (email 1, `1-delivery-attempt-failed`) and Flow06_FinalDeliveryAttempt (`2-final-attempt`). Shopify Flow setup in `delivery-failed/SETUP.md` |
| pickup-reminder | Collection centre pickup: Flow07_PickupLastDay (`1-last-day-to-pick-up`) and Flow08_PickupFinalReminder (`2-final-reminder`), triggered by order tags through Shopify Flow. Setup in `pickup-reminder/SETUP.md` |

## Zoho Campaigns (`zoho/`)
Paste into the campaign's HTML editor. Use single quotes for font names inside `style=""` (Zoho breaks double quotes).

| File | Email |
|---|---|
| welcome/1-welcome | Welcome series, email 1 |
| welcome/2-new-devices | Welcome series, email 2 (new devices) |
| welcome/3-why-point | Welcome series, email 3 (free shipping / why Point) |
| campaigns/moonshot-followup | Moonshot event follow-up |
| survey/1-post-delivery-survey | Post-delivery survey |
| survey/2-survey-reminder | Survey reminder |

## Zoho Bookings: White Glove Service (`zoho/bookings/`)
Paste into each notification's HTML editor in Zoho Bookings. Merge tags use `%...%`. Links use `utm_campaign=white_glove`.

| File | Notification |
|---|---|
| bookings/1-scheduled | Appointment scheduled |
| bookings/2-rescheduled | Appointment rescheduled |
| bookings/3-cancelled | Appointment cancelled |
| bookings/4-completed | Appointment completed |
| bookings/5-reminder | Appointment reminder |
| bookings/booking-page.css | Booking page custom CSS (Workspace Properties > Custom CSS) |

## Tracking (`tracking/`)
`Point_UTM_Tracker.xlsx`: live campaign links and Smart URLs, event and printed-card QR codes, the Shopify notification list, a link map of every email (read from the code in this repository), and the Redington co-op ad links.

## Built-to-order (CTO) items
Shopify emails detect CTO items by the `_cto_product` or `_buildToOrder` line item property (set by the theme). They show each item's `Estimated delivery` property, plus a "Built to order" card: lead time and the 48-hour cancellation rule (invoices, order confirmation, order edited), the deposit balance (order confirmation), and "still being built" when an order ships without its CTO item (shipping confirmation, shipping update, out for delivery, delivered). Each CTO item is listed with its own estimate; if it has none, no estimate is shown.

## Point Concierge (Shopify local delivery)
- `shopify/notifications/local-order-delivered` → Local order delivered (replaces the Zoho White Glove "completed" email)
- `shopify/notifications/local-order-missed-delivery` → Local order missed delivery (replaces the Zoho "We missed you" email)
- Order confirmation shows a Point Concierge / White Glove card when the delivery method is local delivery or the shipping method name contains "Concierge".
