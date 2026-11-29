# Gate.io Leveraged Tokens: Can BTC3L or BTC3S Be Liquidated, What Does the 3x Track, and What Does Holding Cost? (Rebalancing Rules, Fee Math, Full Pair List)

Gate.io's leveraged tokens, which the exchange also markets as Gate ETF leveraged tokens, are spot-traded tokens built to deliver three times one underlying coin's **daily** move. BTC3L is the 3x long bitcoin token, BTC3S the 3x short, and neither has a liquidation price. Two costs come attached: a management fee that Gate's own academy documentation (an article dated August 2021) lists at 0.1% per day, and a rebalancing mechanism that can quietly eat net value when price chops sideways.

That combination defines the use case. These tokens suit a directional trade you plan to close within days. They perform badly as a way to hold crypto for months, and Gate's own 2025 beginner guide says so directly: "Leveraged tokens are generally designed for short-term trades, not long-term investment."

Below: what the 3x actually tracks, the two triggers that fire a rebalance, the fee math that rarely makes it into the headline, and the pairs Gate has confirmed, including the 2025 listings.

> **Short version:** if your thesis is "BTC moves up over the next two or three days," a 3x long token expresses it without margin, collateral or a liquidation price. If your thesis is "BTC moves up over the next year," buy spot. Long holds and range-bound markets are where the daily reset and the daily fee both work against you. 👉 [Browse the live leveraged token pairs on Gate](https://www.gate.com/etf?ref=BVgVBl9c)

## The pairs Gate lists (and why there is no "package" to pick)

Gate's leveraged tokens aren't sold in tiers, plans or bundles. You buy a token on the spot market like any other coin, and the only structural decision is underlying plus direction. Every pair confirmed in Gate's own material is 3x; the exchange's 2025 guide mentions that leverage ratios of 2x exist in the category generally, but no 2x product appears in any of the listings reviewed here.

| Pair | Underlying | Direction | Leverage | Initial net value | Trade |
| --- | --- | --- | --- | --- | --- |
| BTC3L/USDT | Bitcoin | Long | 3x | Not stated in reviewed docs | [Trade BTC3L](https://www.gate.com/trade/BTC3L_USDT?ref=BVgVBl9c) |
| BTC3S/USDT | Bitcoin | Short | 3x | Not stated in reviewed docs | [Trade BTC3S](https://www.gate.com/trade/BTC3S_USDT?ref=BVgVBl9c) |
| ETH3L / ETH3S | Ethereum | Long / Short | 3x | Not stated in reviewed docs | [Find ETH pairs](https://www.gate.com/etf?ref=BVgVBl9c) |
| SOL3L / SOL3S | Solana | Long / Short | 3x | Not stated in reviewed docs | [Find SOL pairs](https://www.gate.com/etf?ref=BVgVBl9c) |
| DOGE3L / DOGE3S | Dogecoin | Long / Short | 3x | Not stated in reviewed docs | [Find DOGE pairs](https://www.gate.com/etf?ref=BVgVBl9c) |
| MAGIC3L / MAGIC3S | MAGIC | Long / Short | 3x | 1 USDT (listed 21 Apr 2025) | [Find MAGIC pairs](https://www.gate.com/etf?ref=BVgVBl9c) |
| OBOL3L / OBOL3S | OBOL | Long / Short | 3x | 1 USDT (listed 8 May 2025) | [Find OBOL pairs](https://www.gate.com/etf?ref=BVgVBl9c) |

New leveraged tokens launch at an initial net value of 1 USDT, the figure Gate used in both 2025 listing announcements. Older pairs such as BTC3L predate those announcements, so no launch value was published in the material reviewed.

## What the 3x actually tracks

A 3x long bitcoin token is engineered to return three times bitcoin's daily performance. Gate's guide gives the clean version: bitcoin rises 2% in a day, the token is designed to rise 6%; a 3x short token would fall 6% in that same day.

The word doing the work is *daily*. Hold the token for a week and you do not get three times bitcoin's weekly move, because each day's result is calculated on the previous day's closing net value. Gate's guide flags the consequence: "Due to daily rebalancing, returns can deviate significantly from expected gains/losses over multiple days." Two days of +10% then −9.1% leaves bitcoin roughly flat, while the leveraged version ends slightly negative after the compounding. Add the daily fee and the drag widens.

## Rebalancing: two triggers, and the arithmetic that explains the drag

**Trigger one, scheduled.** Under normal conditions the position is rebalanced at 0:00 UTC+8 each day, pulling the effective leverage back toward the stated multiple.

**Trigger two, off-cycle.** If the underlying asset moves more than a set threshold from the last rebalance, Gate rebalances immediately to control risk. That threshold was initially set at 15% for the 3x long and short products.

Why the daily reset matters, in Gate's own numbers. You put $100 into BTC3L, which corresponds to a $300 long position at 3x. The next day bitcoin falls 1%, so BTC3L falls 3% and you lose $3. Your position is now worth $97 against $297 of exposure, which is a leverage ratio of 3.06 ($297 ÷ $97). Left alone, the product would drift away from 3x; the rebalance trims exposure back to target.

On a single down day, that trim is housekeeping. Across a choppy month it becomes a cost, because the mechanism sells after declines and adds after gains. Gate's own documentation states it without softening: "When under market volatility, there will be loss of net value due to the rebalancing mechanism."

## What the 0.1% daily fee adds up to

Gate's 2021 academy article is specific about what the management fee covers: "the 0.1% daily management fee of Gate's ETF products already includes all costs, including contract market handling fees and funding rates, as well as loss of open market spreads." In other words, the contract-side expenses that would normally show up as separate line items on a futures position are folded into one number.

Two caveats matter before you budget for it.

The same article lists trading fees and subscription/redemption fees as separate items alongside the management fee, and does not give their rates. So this is not a zero-fee product; spot trades still cost something, and creating or redeeming tokens in the primary market costs something else.

And the 0.1% figure comes from a document dated August 2021. The 2025 guide and the 2025 listing announcements do not repeat it. Treat it as the last published official figure rather than confirmed current pricing, and check the token's info page for the live rate before you size a position.

If the 0.1% is still in force, the annualized drag is easy to compute: 1.001^365 ≈ 1.44, which is roughly 44% of net value per year if you held the token flat. That is an arithmetic estimate from a 2021 figure, not a published Gate number, but the magnitude is the point. A three-day trade costs about 0.3% in management fees. A three-month hold costs roughly 9.5% before any market move. 👉 [See the current pair list and product pages on Gate](https://www.gate.com/etf?ref=BVgVBl9c)

## "No liquidation" is a real feature, and a narrower promise than it sounds

Gate's documentation is unambiguous: leveraged tokens are a spot trading product, so "no matter how the price of the corresponding coin/token changes, there will never be a liquidation." No margin to post, no coins to borrow, no maintenance ratio to monitor at 3 a.m.

Put that beside a margin trade. Going 3x long BTC on margin means a 33% drop wipes the position and the entire principal. A leveraged token has no such trigger, and if bitcoin recovers afterward, BTC3L rises with it, from a lower base.

What the no-liquidation design does not promise is that you keep your principal. A 3x token can lose 60% or more in a sustained downtrend without ever being "liquidated," and the rebalancing described above can lock in part of that damage along the way. The absence of a liquidation price removes one specific failure mode. It does not remove the leverage.

## What the 2025 listings say about the product line

Gate added MAGIC3L/MAGIC3S on 21 April 2025, with trading opening at 09:00 UTC and an initial net value of 1 USDT. OBOL3L/OBOL3S followed on 8 May 2025, trading from 11:00 UTC, same 1 USDT starting value.

The pattern is worth noting for what it implies about supply, not quality. Gate is extending the same 3x long/short wrapper onto smaller-cap tokens, which means you can now take a leveraged directional view on assets that may have no liquid futures market at all. That is useful if you already trade those tokens. It also means the underlying can move violently enough to trigger the 15% off-cycle rebalance repeatedly in a single week, and each of those events can cost net value. Newly listed pairs deserve a look at order book depth before you size anything.

## How to buy, and what to confirm first

Gate's guide lays out the flow:

1. Log into your Gate account.
2. Go to the Leveraged Tokens section.
3. Search the token you want (ETH3L, BTC3S, and so on).
4. Place a buy or sell order on the spot market.
5. Watch price and rebalance details on the token's info page.

Before the first order, three things are worth two minutes each. Read Gate's official leveraged token guide in full; the listing announcements make it a condition of trading and put the risk on you. Confirm the management fee currently shown on the token page, since the 0.1% figure is five years old. And decide your exit before entry, because the product's design rewards a plan and punishes drift. 👉 [Read Gate's official leveraged token guide](https://www.gate.com/help/trade/leverage_tokens/17343/about-leveraged-tokens?ref=BVgVBl9c)

## Which product fits your trade

A directional call on BTC or ETH you intend to close in one to three days: BTC3L, BTC3S, ETH3L or ETH3S, sized so a 30% adverse move is survivable. The daily reset does little damage over that window and the fee is a rounding error.

A long-term bitcoin position: spot BTC. The daily rebalance and the management fee both work against a multi-month hold, and no amount of conviction fixes that arithmetic.

A view that needs custom leverage, a specific liquidation level, or a hedge that stays put: futures or margin, where you set the parameters. Leveraged tokens fix leverage at 3x and reset it daily, which is the opposite of custom.

A leveraged view on a small-cap like MAGIC or OBOL right after listing: check the order book first, and expect the 15% threshold to fire more often than it does on bitcoin.

One last item before you fund anything: open the token's info page and read the fee and rebalance details as they stand today, not as they stood in a 2021 help article. 👉 [Open a Gate account and start from the leveraged token market](https://bit.ly/GateVIP)
