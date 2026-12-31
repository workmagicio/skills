# Example J: walk me through it

**Context**: the customer's own assistant. `todo` has a required `connect` item for TikTok Shop with a `link`
and a `forward` text, and an optional `store_sales` item for Walgreens, Feb 1 to Jul 31.

**Customer**: OK let's do this now, what's first?

**Expected**: the required item only, with its link and who can open it. The optional file waits. Offer the
text for a colleague.

> First, connect TikTok Shop: {link}
>
> It needs someone with admin access to the shop. If that's a colleague, I can give you a short message to
> forward. Tell me when it's done and I'll check that it came through.

**Customer**: Done!

**Expected**: look at the connections before confirming. It shows as connected, while the list still has it
open.

> TikTok Shop is connected. Your checklist will catch up once our team updates it.
>
> The only other item is optional: Walgreens store sales. Want to do that one too?
