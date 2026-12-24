---
layout: default
title: "Google Analytics"
permalink: /help/apps/google-analytics
canonical_url: https://help.practize.io/help/apps/google-analytics
corpus_id: en.app-google-analytics
source_sha256: d52d90169d489cf5380cc26ec6aeec2b52069bc3826258b6fa9d09d28c807eeb
---

# Google Analytics

Count public page views and completed bookings in your practice’s Google Analytics 4 property when visitors opt in.

## Availability and permissions

New connections are available to pilot practices. Existing connections can still be reviewed and disconnected. Open **Settings → Apps → Google Analytics** or follow the link in **Online Booking → Other → Tracking**. You need permission to manage apps and edit Online Booking. GA4 setup requires Online Booking. You can review and disable legacy tracking without activating Online Booking.

## Set up

1. In Google Analytics, open **Admin → Data streams** and select your practice’s web stream.
2. Copy the measurement ID beginning with **G-**. Create a Measurement Protocol API secret for the same stream.
3. Enter both values in Practize and save. If your practice uses legacy tracking, review the effect on Google Tag Manager and Google Ads and confirm the switch. The app shows **Configured** when both values are stored. The environment must also allow analytics for reporting to work.
4. Select **Test event** to check a sample page view with [Google’s validation server](https://developers.google.com/analytics/devguides/collection/protocol/ga4/validating-events). The sample stays out of reports. Validation checks formatting only. To confirm delivery, allow analytics during a test visit to your published page and check the intended property’s Realtime report.
5. Reload settings after your visit. The last sent time records a successful HTTP response. Only choose **Confirm receipt** if you saw that visit in the intended property. **Receipt verified by practice** records your confirmation. Replacing credentials clears this confirmation and requires fresh visitor consent.

## Everyday use

Previously saved Online Booking credentials carry over. Leave the secret blank to keep it for the same stream. Changing streams requires a new secret. **Disconnect** removes the saved measurement ID and secret. Legacy tags on booking pages stay paused.

**Legacy tracking active** lists the pages that can load your practice’s legacy tags. These include Online Booking, Events, Online Courses, Vouchers, Gift Cards and waiting list invitations. Selecting a GA4 stream removes only Online Booking from this list. Other eligible pages can still load legacy tags. **Legacy tracking paused** means the environment blocks tracking or no eligible pages remain.

Choose **Disable legacy tracking** and confirm to stop the practice’s legacy Google Analytics, Tag Manager and Google Ads tags. This keeps the legacy settings and leaves GA4 unchanged.

On configured booking pages, the visitor can allow counting of page views and completed bookings or withdraw permission using the checkbox. A previous choice covering only page views requires a new opt-in. Their choice applies to that practice and stream for the browser tab. An embedded page can still accept consent for the current document if the browser blocks storage. The environment analytics switch must be enabled. Global Privacy Control and Do Not Track suppress collection.

Each eligible public page can send a page view after consent. The fixed page labels are **Home**, **About**, **Blog**, **Services** and **Booking**. Opening the booking form from Home counts as a second page. Moving between form steps and viewing editor previews do not add page views. Each event uses a fresh random identifier, so use these counts for page activity rather than visitor or session totals.

Saving a complete GA4 connection replaces legacy Google Analytics, Google Ads and Tag Manager snippets on the booking entry page. Incomplete changes leave the current setup intact. A hosting website controls its own tags outside the booking iframe.

## Count booking conversions

In your practice’s GA4 property, [mark `booking_complete` as a key event](https://support.google.com/analytics/answer/13128484?hl=en). Use this exact name for both direct bookings and bookings in an embedded form. Avoid adding a second conversion tag in the host website.

With consent, a successful appointment confirmation sends one `booking_complete` event with the **Booking** page label. Opening the form, joining a waiting list, failing validation or refreshing the confirmation does not count. Where payment is taken online, the payment must be captured at confirmation. A card reservation alone does not count, and a later capture does not trigger a browser event.

No booking ID, client details, service, date or amount is sent to Google. A later cancellation does not reverse an event. Use Practize for appointment and payment totals, since consent choices and blocked requests can reduce analytics counts.

## Troubleshooting

- **No page views.** Confirm the practice and stream, check for a message that analytics is disabled, and repeat the test on a published page with consent. A successful validation alone does not confirm delivery.
- **Page views but no conversions.** Complete a test appointment after opting in. Check for `booking_complete` in Realtime and verify that you marked this exact event as a key event. Check the payment status if the appointment requires payment.
- **Unexpected duplicates.** Check whether the host website, Tag Manager or Google Ads also counts the same confirmation. Test the direct booking link and the embedded form separately.

## Limits and changes

Use a separate property or web stream appropriate to your practice. Keep the API secret out of screenshots and support messages. Review the host website’s tracking and consent choices separately from the embedded booking form.

## Related help

[Browse all Practize app guides](https://help.practize.io/help/).
