---
layout: default
title: "Mailchimp"
permalink: /help/apps/mailchimp
canonical_url: https://help.practize.io/help/apps/mailchimp
corpus_id: en.app-mailchimp
source_sha256: 593deff30431869e290ff2246fdb2049b23683e70bb124b76d5132f23e2369dd
---

# Mailchimp

Use Mailchimp to send newsletters to people who have explicitly agreed to receive marketing emails from your practice. Booking an appointment, providing an email address or consenting to treatment does not grant marketing permission.

## Availability and permissions

New connections are limited to pilot practices. Open **Settings → Apps → Mailchimp** with permission to manage apps. Existing users can select **Manage Mailchimp** to review or disconnect their connection.

## Set up

1. Choose **Connect Mailchimp** and authorize the Mailchimp account for this practice.
2. Select one **Mailchimp audience**. If the list is empty, create an audience in Mailchimp and reload Practize.
3. Decide whether to select **Unsubscribe when a client is deactivated**. Choose **Save audience settings**.
4. Select **Enable audience updates** so Practize can receive changes such as unsubscribes. Check this setting again after reconnecting or changing audiences.
5. Enable the newsletter option on the public form you use. For appointments, look under **Online Booking → Other → Mailchimp**. Test with an address you control. Leave the option unchecked first, then explicitly opt in and check the confirmation email.

## Everyday use

Review **Active client preview** before selecting **Sync eligible clients**.

| Preview | What it means |
| --- | --- |
| Consented | The active client has a valid email and recorded permission for this practice and address. |
| Excluded | The client lacks a matching grant or usable address. |
| Blocked or unsubscribed | The address has a recorded withdrawal or provider restriction. Sync skips it. |

The preview counts clients, including people already synced. A retry skips exports already acknowledged for this connection and audience. Only the email address is sent for signup. New subscribers must confirm by email. Check their actual status in Mailchimp before sending a campaign.

## Troubleshooting

- **Missing subscriber.** Check the audience, the original opt-in and whether the person confirmed. A previous import or Mailchimp membership cannot create permission in Practize.
- **Withdrawal.** Use **Withdraw email marketing consent** on the client profile when available. A recipient can also unsubscribe in Mailchimp. Changing the audience or reconnecting does not clear a recorded block.
- **Sync paused.** Local withdrawals still take effect in Practize. Check the audience before your next campaign. If you changed connections or audiences, review outstanding unsubscribes in the previous audience separately.

## Limits and changes

**Disconnect Mailchimp** stops the connection in Practize. It does not remove contacts or stop campaigns already scheduled in Mailchimp. Review those campaigns and remove obsolete connections in Mailchimp.

## Related help

[Browse all Practize app guides](https://help.practize.io/help/).
