# Failed delivery flow: setup

When a courier (Aramex, GIG or PWGS) can't reach a customer:

1. Your team tags the order in Shopify.
2. Shopify Flow sends an event to Klaviyo.
3. Klaviyo emails the customer.
4. If the order still isn't delivered 24 hours later, Klaviyo sends a reminder.

| File | Email | Subject | Preview text |
|---|---|---|---|
| `1-delivery-attempt-failed.html` | Sent straight away | We couldn't reach you for your delivery | Your courier will try again on the next business day. |
| `2-final-attempt.html` | Final attempt notice | Final delivery attempt: your order {{ event.OrderNumber }} | The courier will make one last attempt on the next business day. |

---

## 1. Klaviyo: get a private API key

Go to **Settings → Account → API keys → Create Private API Key**.

- Name it "Shopify Flow".
- Choose **Custom Key**, then set **Events** to Full Access.
- Copy the key. It starts with `pk_`.

## 2. Shopify Flow: "Delivery attempt failed"

Open **Apps → Flow → Create workflow**.

**Trigger:** Order tags added

**Condition:** Tags added includes `delivery-failed`. In Flow this reads: `addedTags` / At least one of / Tag is equal to `delivery-failed`.

**Action 1: Send HTTP request**
- Method: `POST`
- URL: `https://a.klaviyo.com/api/events`
- Headers:

| Key | Value |
|---|---|
| Authorization | `Klaviyo-API-Key pk_YOUR_KEY` |
| revision | `2024-10-15` |
| Content-Type | `application/vnd.api+json` |
| Accept | `application/vnd.api+json` |

- Body:

```liquid
{%- assign f = order.fulfillments | last -%}
{%- assign t = f.trackingInfo | first -%}
{%- assign a = order.shippingAddress -%}
{%- capture addr -%}{{ a.address1 }}{% if a.address2 != blank %}, {{ a.address2 }}{% endif %}, {{ a.city }}, {{ a.province }}{%- endcapture -%}
{
  "data": {
    "type": "event",
    "attributes": {
      "properties": {
        "OrderNumber": {{ order.name | json }},
        "Courier": {{ t.company | json }},
        "TrackingNumber": {{ t.number | json }},
        "TrackingUrl": {{ t.url | json }},
        "Phone": {{ a.phone | default: order.phone | json }},
        "ShippingAddress": {{ addr | json }},
        "OrderStatusUrl": {{ order.statusPageUrl | json }}
      },
      "metric": { "data": { "type": "metric", "attributes": { "name": "Delivery Attempt Failed" } } },
      "profile": { "data": { "type": "profile", "attributes": {
        "email": {{ order.email | json }},
        "first_name": {{ order.customer.firstName | json }}
      } } }
    }
  }
}
```

**Action 2: Remove order tags** `delivery-failed`. Removing the tag means your team can add it again if the next attempt also fails.

**Optional Action 3: Add order tags** `delivery-failed-logged`. This keeps a record on the order of the email being sent.

Turn the workflow on. Then test it on one of your own orders. In Flow, the run log should show a `202` response, and in Klaviyo, **Analytics → Metrics** should list "Delivery Attempt Failed".

## 3. Shopify Flow: "Order delivered" (lets the reminder stop)

Make a second workflow. Its HTTP request is the same as in section 2, except:

- **Trigger:** Fulfillment event created
- **Condition:** `fulfillmentEvent.status` is equal to `DELIVERED`
- **Body:** use the body from section 2, with two changes. Change the metric name to `"Order Delivered"`. Keep only the `"OrderNumber"` line in `properties`.

If a courier doesn't update the delivery status in Shopify, your team can mark the order as delivered with a tag instead. In that case, make a third workflow:

- **Trigger:** Order tags added
- **Condition:** tag `delivered`
- **Action:** send the same "Order Delivered" event.

## 4. Klaviyo flows: `Flow05_DeliveryFailed` and `Flow06_FinalDeliveryAttempt`

1. **Create Flow → Build your own.**
   - Trigger: metric **Delivery Attempt Failed**. The metric only appears after the first test event has been sent.
   - Flow filters: none.
2. **Email 1:** paste `1-delivery-attempt-failed.html`.
   - Turn **Smart Sending OFF**. Otherwise a second failed attempt within 16 hours won't be emailed.
   - Turn UTM tracking off as well, since this is a service email.
3. **Time delay:** 1 day.
4. **Conditional split:** *What someone has done* → **Order Delivered** → **zero times** → **since starting this flow**.
   - **YES:** Email 2, `2-final-attempt.html`, with Smart Sending OFF.
   - **NO:** end.
5. **Reply-to address.** Set it on both emails to an inbox your team checks, e.g. orders@ or support@. Customers send their alternative number by replying to the email.
6. **Mark both emails Transactional.**
   - In each email, go to **Settings → Transactional** and request Klaviyo's approval. Approval usually takes about 1 day.
   - Transactional emails also reach customers who have unsubscribed from marketing.
   - You can remove the unsubscribe line in the footer only after Klaviyo has approved the emails.
7. Set both emails to **Live**.

**WhatsApp or SMS later:** add an SMS or WhatsApp step after Email 1 in the same flow. The same event details are available to it, e.g. `{{ event.OrderNumber }}` and `{{ event.Courier }}`.

## 5. Team process

| When | Who | What |
|---|---|---|
| The courier reports a failed attempt | Ops | Add tag `delivery-failed` to the order |
| A customer replies with a new number | Customer service | Send the number to the courier, and add it to the order's shipping phone |
| The second re-delivery attempt fails | Ops | Cancel the order. Refund the cost of the products only, not the delivery fee or payment charges |
