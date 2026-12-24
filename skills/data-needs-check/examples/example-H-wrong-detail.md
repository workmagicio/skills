# Example H: some dates are in, is the detail right?

## Not a detail the list accepts

**On record**: the page's `ask` has Kroger store sales, Feb 1 to Jul 31. Store sales are needed by ZIP code.

**Account**: daily totals show Kroger sales for Apr 5 to Apr 11. The uploaded rows for those days are by region.

**Customer**: What date range do you need from Kroger?

**Expected**: check how the rows are located before leaving any dates out. Region isn't ZIP code, so ask for the full
range.

> Feb 1 to Jul 31, by day or by week, with ZIP code, number of orders and sales amount. Please include Apr 5 to Apr
> 11 too: what we have for that week is by region, and we need it by ZIP code.

## A detail the list accepts

**On record**: the page's `ask` has website sales, Feb 1 to Jul 31.

**Account**: uploaded website sales by DMA, Feb 1 to May 31.

**Customer**: What date range do you need for our website sales?

**Expected**: website sales can be by DMA, so those dates are in. Ask only for the rest.

> Jun 1 to Jul 31, by day, with number of orders and sales amount. DMA is fine, the same as the file we have for Feb 1
> to May 31.
