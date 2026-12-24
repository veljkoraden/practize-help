---
layout: default
title: "Zapier"
permalink: /help/apps/zapier
canonical_url: https://help.practize.io/help/apps/zapier
corpus_id: en.app-zapier
source_sha256: b5eb6e69ac43bb22979b5350028a552b03f1b82c14e5ac501098f18501d6c217
---

# Zapier

A Zap is an automation that runs an action when something happens in another app. For example, you could use **New Booking** to add the start and end times of each appointment to a private spreadsheet.

## Availability and permissions

The New Booking pilot requires access to both the Practize pilot and the private Practize integration in Zapier. If you see **In progress** without a setup button, your practice cannot start the pilot yet. Ask the practice owner to check your Apps permissions. A public Zapier listing is not required.

## Set up

1. In Practize, open **Settings → Apps → Zapier → Set up Zapier**. If already connected, choose **Manage Zapier**.
2. Select **Create read-only key**. Copy the key before hiding it or leaving the page. Practize shows it once. Keep it out of email, screenshots and support requests.
3. In your invited Zapier account, create a Zap. Choose the private Practize app and **New Booking**, then paste the key into the Practize connection prompt.
4. Choose a destination and map only the fields you need. For a spreadsheet, use separate columns for the event ID, start time and end time. Restrict access to the sheet.
5. Test with a sample appointment containing no real client information. Turn on the Zap, create another test appointment and confirm one new row appears. Check the run in Zap history.

## Everyday use

Zapier checks periodically. **Last successful check** in Practize means the connection read booking data. A connection test can update this time. Use Zap history and the destination to confirm an action completed.

The pilot shares a stable event ID and the appointment start and end times, including the time zone offset. It omits names, contact details, notes, service names and booking links. Editing an appointment keeps its event ID. The trigger does not send separate rescheduling or cancellation events.

## Troubleshooting

- **Missing appointment.** Check that the Zap is on and that the last check occurred after the booking. A booking removed before the next check may be missed. Each check reads up to 100 recent bookings. After a long interruption or a larger burst, compare the destination with Practize and contact support before replaying anything.
- **Duplicate action.** Compare event IDs in Zap history and the destination. Two separate Zaps can each process the same event.
- **Lost or exposed key.** Choose **Replace key** and reconnect every Zap using the previous key. The old key stops working immediately.

## Limits and changes

Existing integrations may have additional triggers and shared fields. Review them under **Existing triggers and shared fields**. The pilot key does not grant access to those fields.

**Disconnect Zapier** stops all Zapier triggers for this practice and revokes the key. Reconnecting with a new key enables only New Booking. Records already copied to a destination remain there.

## Related help

[Browse all Practize app guides](https://help.practize.io/help/).
