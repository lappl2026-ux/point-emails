# Collection centre pickup reminders: setup

These emails are for orders shipped to a GIG collection centre that the customer hasn't picked up yet. Your team triggers each email by adding a tag to the order. It works the same way as the failed-delivery flow.

| Tag your team adds | Klaviyo event | Klaviyo flow | Email | Subject | Preview text |
|---|---|---|---|---|---|
| `pickup-last-day` | Pickup Last Day | `Flow07_PickupLastDay` | `1-last-day-to-pick-up.html` | Today is the last day to pick up your order | Collect it today to avoid storage charges from GIG. |
| `pickup-final-reminder` | Pickup Final Reminder | `Flow08_PickupFinalReminder` | `2-final-reminder.html` | Final reminder: pick up your order within 48 hours | Your order goes back to our warehouse in 48 hours if it isn't picked up. |

You can reuse the Klaviyo private API key from the failed-delivery setup.

---

## 1. Shopify Flow: two workflows

Build the first workflow, then duplicate it for the second (••• → Duplicate). In the copy, change only the tag and the metric name.

Open **Apps → Flow → Create workflow**.

**Trigger:** Order tags added

**Condition:** Tags added includes `pickup-last-day`. In the second workflow, use `pickup-final-reminder`.

**Action 1: Send HTTP request**
- Method: `POST`
- URL: `https://a.klaviyo.com/api/events`
- Headers: the same as the failed-delivery flow:

| Key | Value |
|---|---|
| Authorization | `Klaviyo-API-Key pk_YOUR_KEY` |
| revision | `2024-10-15` |
| Content-Type | `application/vnd.api+json` |
| Accept | `application/vnd.api+json` |

- Body (in the second workflow, change the metric name to `"Pickup Final Reminder"`):

```liquid
{%- assign f = order.fulfillments | last -%}
{%- assign t = f.trackingInfo | first -%}
{%- assign cc = "" -%}
{%- for attr in order.customAttributes -%}
  {%- if attr.key == "Collection Centre" or attr.key == "collection_centre" or attr.key == "Collection Centre Name" -%}{%- assign cc = attr.value -%}{%- endif -%}
{%- endfor -%}
{
  "data": {
    "type": "event",
    "attributes": {
      "properties": {
        "OrderNumber": {{ order.name | json }},
        "CollectionCentre": {{ cc | json }},
        "TrackingNumber": {{ t.number | json }},
        "TrackingUrl": {{ t.url | json }},
        "Phone": {{ order.shippingAddress.phone | default: order.phone | json }},
        "OrderStatusUrl": {{ order.statusPageUrl | json }}
      },
      "metric": { "data": { "type": "metric", "attributes": { "name": "Pickup Last Day" } } },
      "profile": { "data": { "type": "profile", "attributes": {
        "email": {{ order.email | json }},
        "first_name": {{ order.customer.firstName | json }}
      } } }
    }
  }
}
```

**Collection centre name.** The body takes the name from the order's additional details, where it appears in the Notes card. To use the metafield instead, replace the `for` loop with `{%- assign cc = order.metafields.NAMESPACE.KEY.value -%}`, using the metafield's namespace and key from Settings → Custom data → Orders.

**Action 2: Remove order tags.** Remove `pickup-last-day` (or `pickup-final-reminder` in the second workflow), so the tag can be added again if needed.

**Optional Action 3: Add order tags.** Add `pickup-last-day-sent` (or `pickup-final-reminder-sent`), so the order shows which reminders have gone out.

Turn both workflows on. Test each one on your own order. The Flow run log should show a `202` response, and both metrics should appear in Klaviyo under **Analytics → Metrics**.

## 2. Klaviyo: two flows

For each flow:
1. Go to **Create Flow → Build your own**.
   - **Trigger:** the metric, **Pickup Last Day** or **Pickup Final Reminder**. A metric only appears after its first test event.
   - **Flow filters:** none.
2. Add one email and paste in its HTML.
   - **Smart Sending:** off. Otherwise the final reminder could be blocked if it follows the first email within 16 hours.
   - **UTM tracking:** off.
3. **Reply-to:** set it to an inbox your team checks.
4. **Transactional:** request transactional approval for the email, so it also reaches customers who have unsubscribed from marketing.
5. Set the email to **Live**.

The emails use these event values: `event.OrderNumber`, `event.CollectionCentre`, `event.TrackingNumber`, `event.TrackingUrl`, `event.Phone` and `event.OrderStatusUrl`. If the centre or phone is missing, the email shows a default instead ("your collection centre" or "the number on your order").

## 3. Team process

| When | Who | What |
|---|---|---|
| The parcel's last free pickup day (morning) | Ops | Add `pickup-last-day` |
| The parcel still isn't collected the next day | Ops | Add `pickup-final-reminder`. This tells the customer it goes back to the warehouse within 48 hours. |
| The customer replies or messages | Customer service | Help them arrange pickup, or arrange redelivery once the parcel is back |
| The parcel is returned to the warehouse | Ops | Follow the usual return process |

**Check with GIG:** confirm how long it holds parcels and what storage fee it charges, so your team tags orders on the right day. The emails only say GIG "may" charge a fee and don't give an amount.
