---
name: wedding-vendors
description: Find, compare and shortlist wedding and event vendors (venues, churches, florists, DJs, bands, photographers, videographers, caterers, cakes, hair & makeup, dresses and suits, transport, stationery, planners) using rice's Agent-Ready directory, which has each business's own prices, packages, open dates and tour slots. Use this whenever someone is planning a wedding, engagement party, rehearsal dinner or similar event and wants suppliers, a shortlist, price estimates, availability for a date, or a venue tour, even if they never mention rice.
---

# Finding wedding vendors with rice

rice's MCP tools return listings that businesses publish and maintain themselves. That's the whole value: you can answer with a real price for their guest count and a real open date, where a web search would give a guess. Everything below is about not wasting that advantage.

## The flow

1. **Gather the search.** Category, area, guest count, budget, date (or a few candidate dates) and the feel they want (vibe, music genre). If something that changes the answer is missing, usually guest count or date, ask once or make a clearly stated assumption. Don't stall on optional details.
2. **Search.** Call `search_connected_vendors` with everything you have, including `guestCount`, `maxBudget` and `candidateDates`. Use `matchScore` and `matchReasons` to explain fit in your own words.
3. **Read the listings that fit.** Call `get_vendor_manifest` for the two to four best results. Packages and inclusions often change the real cost.
4. **Check the date.** Call `check_vendor_availability` with the couple's dates for every vendor you recommend. Search results hint at open dates, but this call is the source of truth. Never say a vendor is free on a date you haven't checked.

When the user asks for several categories, run the flow for each one and present them together.

## Getting the estimate right

Listings price in one of three ways, sometimes combined. Work the number out instead of copying a field:

- `pricePerGuest`: multiply by the guest count.
- `basePrice`: a flat fee.
- `minimumSpend`: the floor. If per-guest × guests comes out lower, the couple still pays the minimum. Say so, because it's the most common surprise. For example, €110 × 60 guests = €6,600, but a €7,500 minimum means about €7,500.

A package's `pricingType` (`flat` or `per_guest`) works the same way. Always give the currency from the `currency` field. Call these estimates: the vendor confirms the final quote. If a vendor's estimate is over the stated budget, keep it only if you say so plainly.

## Presenting a shortlist

For each vendor, give the name, one line on why it fits, the estimated cost for their numbers, and whether their date is open (or the nearest open dates). Then add a short recommendation. A compact table works well when comparing three or more.

- Only present vendors the tools returned. If a category comes back empty, say rice has nothing listed for it yet and suggest widening the area, dates or budget, or looking elsewhere. An honest gap beats an invented vendor.
- Prefer `verified: true` listings, and point out any that are unverified (the business hasn't confirmed its email yet).

## Tours, enquiries and bookings

rice doesn't message vendors or hold dates for you. When the user wants a tour, a quote or to book:

1. Use `check_vendor_availability` to find real open tour or consultation slots and offer them with date and time.
2. Draft the enquiry using the vendor's contact details from the manifest: who they are, the date, guest count, what they'd like, and the slot they want.
3. Send it only with the user's go-ahead, through whatever email or messaging tool you have. If you have none, hand over the draft and the contact details. Don't describe a tour as booked until the vendor has confirmed it.

`register_or_update_vendor` is for businesses managing their own listing. Don't call it while helping a couple.
