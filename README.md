# Hotel bookings: what drives cancellations, and what they cost

![Cover](docs/cover.png)

119,390 bookings across two hotels, 37.0% of them cancelled. This project finds which bookings cancel, puts a number on the room revenue that walks out, and turns it into a policy the front office can use.

**Tools:** Python (pandas, matplotlib), Power BI

![Cancellation rate by lead time](docs/cancellation-by-lead-time.png)

## Live dashboard

[Open the interactive dashboard](https://files.instinct.com/i1a3zj234y4m-five-live-dashboards-from-my-bi/hotel) to filter by year, hotel and market segment. The cancellation rate and the revenue at risk are recomputed as you change them.

It is built from this repository's own output tables, so the filters change the view and never the numbers.


## The question

A cancellation is a room that was held and then has to be sold again late, usually cheaper. The hotel needs to know which bookings to expect it from, whether the answer is a policy it controls, and what the loss is worth in money rather than percentage.

## The data

The Hotel Booking Demand dataset: one row per booking, 32 columns, two hotels in Portugal, July 2015 to August 2017. Arrival date, lead time, market segment, distribution channel, deposit type, previous cancellations, average daily rate, nights and the cancellation flag.

## What I did

The notebook works through the raw file in order: load, check what is missing, fix the two fields that break a groupby, then cut the cancellation rate by the things a hotel can actually act on (lead time, market segment, channel, booking history, month), and value the lost room revenue as average daily rate times nights.

Each step ends in a chart saved to `docs/`, so the same figures can go straight into a slide or a report. The Power BI report on the same data is the version for a reader who will not open a notebook.

## What it shows

- **37.0% of bookings cancel:** 41.7% at the city hotel, 27.8% at the resort hotel.
- **Lead time is the driver.** 9.6% of bookings made within a week cancel. Bookings made more than a year ahead cancel 67.7% of the time, and the rate climbs at every step in between. 77,536 of the 119,390 bookings sit in the 31 to 365 day band, where it runs 37.7% to 55.5%.
- **Groups are the leak.** Group bookings cancel 61.1% of the time on 19,811 bookings, against 36.7% for Online TA, 18.7% for Corporate and 15.3% for Direct.
- **A prior cancellation predicts the next one.** Guests with at least one previous cancellation cancel 91.6% of the time. Repeat guests cancel 14.5%.
- **The peak season is not the safe season.** August is the busiest month (13,877 bookings) and the most expensive (average daily rate 140), and the cancellation rate stays between 30% and 41% all year. Volume and loss arrive together.
- **What it costs.** Cancelled stays carry 16.7M of 42.7M in room revenue, 39.1% of the book, and 154,217 of 409,257 room nights. August alone loses 3.0M and July 2.5M.
- **The deposit field is a trap.** "Non Refund" bookings cancel 99.4% of the time, which is how the flag was recorded, not a policy effect. I left it out of the recommendations.

## What I would do with it

1. **Size the overbooking buffer from lead time.** A room sold 180 or more days out comes back about 55% to 68% of the time. That is a rate you can plan against.
2. **Put a deposit or staged payment on long-lead group and Online TA bookings.** Test it on one segment for one season instead of across the board.
3. **Flag prior cancellers in the booking flow.** The field is already there and it separates 91.6% from 33.9%.
4. **Protect repeat and direct bookings.** They cancel at 14.5% and 15.3%, so a direct offer to a returning guest is cheaper than replacing a cancelled group block in August.

## Limits

- Two hotels in Portugal, ending August 2017. The rates and the patterns are theirs.
- `adr` is the rate recorded on the booking, so the revenue figures are book value, not cash collected.
- 715 bookings have zero nights and 180 have no guests. They stay in the totals so the headline numbers match the raw file, and they change no conclusion.

## In this repo

- `notebooks/01_cancellation_analysis.ipynb` — the analysis, with outputs and charts
- `powerbi/hotel-bookings.pbix` — the dashboard version
- `docs/` — charts and dashboard screenshots
- `data/` — where the CSV goes (not committed)

## Tools

SQL Server and T-SQL · Power BI and DAX · Python · DuckDB where the project uses it.
