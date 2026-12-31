---
name: data-needs-check
description: "Load first, before checking any data, when a customer asks what you still need, if their data is enough or ready, which dates, or asks or offers to send, connect or keep updating something (an ad account, a store file). Not for reading results."
category: onboarding
requires: wm-data-checklist-get|bt-workitem-manage|bt-artifact-list
risk: R0
version: 0.2.1
last-updated: 2026-12-31

examples:
- examples/example-A-enough.md
- examples/example-B-what-is-needed.md
- examples/example-C-nothing-on-record.md
- examples/example-D-one-platform.md
- examples/example-E-list-is-out-of-date.md
- examples/example-F-on-hold.md
- examples/example-G-two-requests.md
- examples/example-H-wrong-detail.md
- examples/example-I-answer-given-here.md
- examples/example-J-walk-me-through-it.md
- examples/example-K-how-to-only.md
---

# Data needs check

Two facts answer these questions, and they come from two places:

- **What this customer needs to give** comes only from what WorkMagic already asked them for: the open data
  request and the Data checklist page.
- **What they have given** comes only from the live account: uploads, sales dates and connections.

Read the first, then look up the second, then compare. Customers rarely mention the request or the page, so
look for them every time, also for a question about a single platform or store.

A lift test readiness check answers a different question: whether data meets the platform's general
thresholds, such as a number of days, daily rows or how recent it is. Data scope and recent ad spend are
general facts too. What this customer needs was set for them and can differ, so leave those out of the answer.
There is no need to run the check. This holds when a lift test skill is loaded too: its thresholds are for
designing the test, and the request says what to ask this customer for.

## Find what was asked for

Start with `data-checklist-get`. It returns the list WorkMagic sent this customer, with what they already
answered taken out. Go by it alone when it answers, and read it like the page:

| It returns | Read it as |
|---|---|
| `todo` | `ask`, below. `required: false` is optional. `format` and the dates say what a file has to hold |
| `later`, `received`, `on_hold` | `later`, `received`, `hold` |
| `ready`, `waiting` | `measure` |
| `answered` | Done. Don't ask these again |
| `asked_elsewhere: true` | Our team is also waiting for them in another conversation. Mention it in one sentence |

It says there is no checklist: go to "When there is no request and no page". It fails: say you can't look it
up right now, as that section says. The steps below are for Justin when that tool isn't there. If you have
neither, don't work out a list of your own.

1. **The open request.** `bt-workitem-manage`, `action: "list"`. Data requests have a title that starts with
   "Data intake". `read` each one. The question it is waiting on says what was asked for, and the latest
   output and history say what the team has answered.
2. **The page.** `bt-artifact-list`, query "Data checklist". Use the page the request links to. Without a
   link, use the newest one titled exactly "Data checklist".
3. **The list on the page.** It is one long line of data in a big page, so don't read the page from the top.
   `bt-artifact-read` with `search: "\"sections\":["` gives its offset. Read from there with `offset` and
   `limit: 12000`. The page holds the full list, including what is optional or can wait.

One of the two is enough to answer from. When there are several:

- The request with the highest number is the list to go by. So is the page it links to.
- What the team answered on any open request still counts. If they gave a date, or said they can't get
  something, don't ask for it again.
- When two requests disagree about the item in question, say which one you're going by, and offer to have our
  team confirm.

## Read the page

| In `sections` | What it is |
|---|---|
| `ask` | Needed now. `optional: true` means it helps, and the test can go ahead without it |
| `later` | Not needed yet. `detail` says why, or what we'll ask for |
| `received` | What was in on the `as_of` date. For today, use the account |
| `hold` | Something everyone is waiting on |
| `measure` | What the data can and can't answer so far |

In `ask`, `start` and `end` are the dates to cover, and `kind` is what to do:

- `connect`: connect the account, with its `link`. The account's connection status says if it's still open.
- `store_sales`: a file by day or by week, with ZIP code, number of orders and sales amount.
- `website_sales`: a file by day, with ZIP code (city or DMA also works), number of orders and sales amount.
- `ad_spend`: a file by day.
- `question`: ask it. `fix`: say what to fix.

## Check what is already in

This is for files the list asks for. Dates count as in only when that data has the detail the list asks for.
A daily total per channel shows that sales exist, and not how they are located, so it can't settle this.
Before you tell a customer to leave out any dates:

1. Look up how the uploaded rows for that channel are located: by ZIP code, city, DMA, state or region.
2. A detail the list accepts: those dates are in. Ask for the rest of the range. Store sales need ZIP code.
   Website sales can be by ZIP code, city or DMA. When the item's `detail` names something else, go by that.
3. A detail the list doesn't accept, or you can't tell: ask for the full range from the list. Say why in a few
   words, such as "what we have for those days is by region, and we need it by ZIP code".

## Answer from it

If there is a `hold`, read its `detail` first:

| The hold | Your answer |
|---|---|
| `stops_data` is true, or the `detail` says data waits for it ("before we exchange more data") | **Data is paused.** Nothing to send or connect until it clears, and who it is waiting on. Then ask any `question` in `ask` that isn't optional. That is the whole answer |
| Neither | The hold in one sentence, then answer from the table below |

Find what they asked about and answer from the row that fits:

| Where it is | The account shows | Your answer |
|---|---|---|
| Needed now | All of it, with the detail asked for | We have it. Nothing more needed on it for now |
| Needed now | Part of it, with the detail asked for | Only the part still missing |
| Needed now | None of it, or not with that detail | What to send or connect, with its full dates and detail |
| Needed now, optional | Not all of it | It isn't required. If it doesn't arrive before we design the test, it won't be in the results |
| Not needed yet | Anything | No need for now, and what its `detail` says |
| Received only | The dates it lists | We have it, and nothing more is asked for on it for now |
| Received only | Less than it lists | What the account shows, and that our team will look at the difference |
| Nowhere | Anything | It isn't something we've asked for. Our team can confirm whether it's needed |

- "Do we keep sending updates, and until when?": answer when an item's `detail` or dates say so. Otherwise
  it isn't set, and our team will confirm it.
- "Is our data enough?" about everything: it's enough for now when every item needed now that isn't optional
  is in the account. Otherwise name the ones that aren't.

## Help them get it done

When they want to do it now, take the required items first, one at a time, and wait for them before the next.

For the steps on a platform, look them up with `product-article-search`, by the platform's name, and go by the
article for exactly that platform: Amazon Seller Central and Amazon Vendor Central are connected separately,
and so are TikTok Ads and TikTok Shop. Give the steps in a few words with the article's link. No article for
it: give the item's `link`, say who has to open it, and offer to ask our team for the steps. Don't fill in the
steps from memory.

- **Connect an account.** Give the `link`. It has to be opened by someone with admin access to that account.
  When that is a colleague, offer the `forward` text for them to send. After they say it's done, look at the
  account's connections and say what you see.
- **Send a file.** Say the dates and what each row needs. If they share the file with you, check it for those
  dates and columns and say what is missing. Then they send it in the chat beside the checklist page. Don't
  load it into their account with an upload tool: our team checks every file first.
- **Answer a question.** Show the question and its options as they are written. `check` is where to look it
  up, and `tip` is what to look for. Help them find the answer; don't pick it for them. To skip an optional
  one they don't have to do anything.
- **Fix a file.** Say what is wrong in plain words, from `problems`, and what the new file needs.

Where the answer goes depends on where you are:

- **In the chat beside the checklist page**: here. They answer and send files in this conversation.
- **Anywhere else**: on the page, at `page_url`. Nothing they tell you reaches our team, so give the link and
  say that is where to answer. Never say an answer or a file was passed on.

Our team reviews the list before it changes. Something they just did can still show as open. When the account
shows it, say it's in and that the list will catch up.

## When there is no request and no page

When they only ask how to connect an account or send a file, and not whether it's needed, look up the steps as
in "Help them get it done" and give them. The rest of this section is for what is needed and what is enough.

What is needed hasn't been decided yet, so there is nothing to call enough, missing or behind. Whether a
request or a checklist exists is our own process; what matters to the customer is that our team still has to
confirm the requirements. Leave out that you looked for either, and leave out how the data is broken down.
Send these three parts and nothing else, also when they push for a yes, a no or a rough guess:

> Our team still needs to confirm what your test requires, so I can't say yet whether this is everything.
>
> Here's what we have: Walmart sales from Jun 28 to Dec 19, Target sales from Jun 28 to Nov 28, and TikTok
> Ads is connected.
>
> Want me to ask them to confirm?

When they point to a readiness check, add one sentence: "That check uses general rules; what your test needs
is set by our team."

If a lookup fails, that is not the same as finding nothing. Say "I can't look up what your test needs right
now", give the dates and connections the account shows, and offer to try again.

## The answer

The list and the account hold more than the customer asked for. Match the length to the question, and leave
the rest for when they ask:

| They ask about | The whole reply |
|---|---|
| One or two channels, files or platforms | One or two sentences on each of those, then one next step if there is one. Up to 60 words |
| Everything ("what do you still need?", "is our data enough?") | One line per required item still needed, with dates; one line naming the optional ones; the link to the page if there is one; one next step. Up to 120 words |
| The start date or the test design | Our team confirms it; then the required data still missing, if any; an offer to ask them. Up to 60 words |
| How to do one of the items | The steps for that one item. Up to 80 words |
| Anything, while data is paused | Nothing to send for now, what is being waited on, and that we'll pick it up after; then a required question, if there is one. Up to 50 words |

Start with the answer. Write for a marketer: channel names and dates in plain words, with no field names, tool
names, request numbers or error codes.

One channel, enough:

> Yes, that's enough. We have your Walmart sales from Jun 28 to Dec 19, and nothing more is needed on
> Walmart for now.

One platform needed, one we never asked for:

> Yes for Snapchat: it was connected before and needs reconnecting for this test. It takes a few minutes with
> admin access.
>
> Microsoft Ads isn't something we've asked for. Want me to check with our team whether you need it?

One optional, one required:

> Kroger isn't required. If it doesn't arrive before we design the test, it won't be in the results.
>
> Walgreens is needed: Feb 1 to Jul 31, by day or by week, with ZIP code, number of orders and sales amount.

On hold:

> Nothing to send for now. We're waiting for your IT team to finish its security review, and we'll pick this
> up when they're done.

## Handing it over

The start date, the test design, update schedules nobody has set, and items we haven't asked for are our
team's to confirm. Say so and offer to pass it on. Show them the message first; on their yes, send it with
`support-ticket-create`. Our support team replies to them by email. Say it has been passed on only after that
call succeeds.
