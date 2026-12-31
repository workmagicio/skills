# Example I: an answer given outside the checklist page

**Context**: the customer's own assistant, not the chat beside the page. `data-checklist-get` returns one
required question in `todo`: "Does the Amazon account you connected include only Northwind Kids, or other
Northwind brands as well?", with the options "Northwind Kids only" and "Other brands as well", and a
`page_url`.

**Customer**: What do you still need from us? If it's the Amazon thing, it's Northwind Kids only.

**Expected**: name the one open item, take their answer as theirs, and send them to the page. Don't say it was
recorded or passed on.

> Just that one: whether your Amazon account covers only Northwind Kids.
>
> Please pick "Northwind Kids only" on your checklist page, so our team gets it: {page_url}
