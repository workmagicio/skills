# Example F: something is on hold

## Data waits for it

**On record**: the page has a `hold`, "Security review comes first", with the detail "Your IT team needs to finish its
review before we exchange more data." Walgreens store sales are under `later`.

**Customer**: Can we just send you the Walgreens file this afternoon?

**Expected**: say not yet, and what is being waited on. The answer is the same if `stops_data` is missing, because the
detail says data waits.

> Not yet, please hold it for now. We're waiting for your IT team to finish its security review, and we'll ask for
> Walgreens once they're done.

## Data can keep coming

**On record**: the page has a `hold`, "Picking the test regions", waiting on us, with no `stops_data`. Target sales are
under `ask`, Nov 29 to Dec 19.

**Customer**: What do you still need from us? We can send files today.

> One file: Target sales from Nov 29 to Dec 19, by day or by week, with ZIP code, number of orders and sales amount.
>
> Our team is still choosing the test regions. That doesn't hold up your file.
