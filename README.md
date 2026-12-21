# Auction Market Theory

**Forman Hossain** · Futures market research · [LinkedIn](https://www.linkedin.com/in/forman-hossain/)

**When futures prices revisit a high-volume zone, do they spend more time there than in a comparable price band chosen without volume data?**

I designed both tools for use across futures markets, including E-mini S&P 500 (ES), E-mini Nasdaq-100 (NQ) and Gold (GC). The first example shows my C# indicator on an **ES chart in ATAS**. The second shows a **Python volume profile for NQ**.

## ES | E-mini S&P 500 futures in ATAS

![ES futures in ATAS with price inside a shaded prior-day band and weekly reference levels above it](atas-prior-day-band.png)

I built a C# indicator for ATAS to track live prices against daily and weekly volume zones. In this ES snapshot, the broader market bias reads **bearish**, yet the current price is **inside the prior-day band from 7,304.88 to 7,345.13**. Those observations answer different questions. The bias describes direction. The band shows where the market is trading relative to earlier activity.

The indicator updates as price moves above, inside or below the band. For a market review, I can use those changes to distinguish a brief crossing from a sustained return. A single snapshot cannot tell me which will follow.

## NQ | E-mini Nasdaq-100 futures volume profile in Python

![NQ futures volume profile with the longest horizontal bars near the top of the session range and a peak at 26,830.29](nasdaq-profile.png)

I built **Auction Context Engine**, the earlier Python prototype, to estimate volume by price from five-minute bars and classify the shape of each session’s profile.

In this NQ example, longer bars indicate more estimated volume. The peak sits near the upper end of the range at **26,830.29**, while the displayed price is **26,825.50**. That puts price 4.79 points below the estimated peak. The chart gives a reference level for tracking a return, while the likelihood of a return remains an open question.

Five-minute bars summarize trades across a range of prices. The profile is therefore an estimate of how volume was distributed within each bar.

## AMT Order Flow Entry

**When price returns to a volume zone, do simulated outcomes vary by time of day?** I built AMT Order Flow Entry in C# for ATAS to study this question on five-minute E-mini Nasdaq-100 futures (NQ) charts. The earlier indicator maps volume zones. This one tracks what happens after price returns to a zone and meets the criteria for an accepted retest.

![Five-minute NQ chart with a green L AMT hold marker at the prior day’s value area high](amt-retest.png)

*The green “L AMT hold” marker shows a long retest near the prior day’s value area high. This historical example illustrates how the indicator labels a setup.*

Across **61 sessions**, I recorded **69 simulated retest trades**. I grouped each trade by the time it opened, even if it closed in another window.

| Entry window (Eastern time) | Simulated trades |
| --- | ---: |
| 8:30 p.m. to 8:00 a.m. | 35 |
| 9:30 a.m. to 3:30 p.m. | 21 |
| All other times | 13 |
| **Total** | **69** |

Just over half of the entries occurred overnight. That window covers more hours than the daytime window, so the raw counts alone cannot tell us when retests were more frequent per hour.

I compared three exit targets using the same 69 entries. The simulation excludes commissions and slippage. A follow-up study could test whether differences across time windows persist on a separate sample after trading costs.

## Proposed study of price persistence across futures markets

I would run the comparison separately for each futures market. For example, I would match an ES revisit with another ES entry, then repeat the analysis independently for NQ and GC. This would let me check whether the pattern holds across markets or depends on the contract. A wider band gives price more room to stay inside, and a quiet period may produce more closes inside any band. I would address both effects before attributing a difference to volume.

| Design choice | Proposed approach |
| --- | --- |
| Define the event | Fix each zone using completed sessions. Record the first entry from outside the zone during the next session. |
| Choose a comparison | Select bands without using volume. Match their width and location in the prior range, then compare entries at similar times of day and levels of recent volatility. |
| Measure persistence | Count how many of the next 30 one-minute closes fall inside each band. Include closes after an exit and return. |
| Estimate the difference | Subtract the matched band’s count from the volume zone’s count for each pair. Report the average difference, number of pairs and number of sessions. |
| Check reliability | Set the matching rules on earlier sessions and evaluate them on later ones. Exclude overlapping windows and estimate uncertainty by resampling whole sessions. |

**Illustrative example.** If 18 of 30 closes fall inside the volume zone and 12 fall inside its matched band, the difference is six closes, or 20 percentage points. These numbers illustrate the calculation only. The count measures occupancy at one-minute intervals and can include several separate visits.

I would also check whether the result holds over 15 and 60 minutes. A consistent positive difference would support the persistence hypothesis. It would still leave the direction of the next move and the profitability of any trading strategy unresolved.

---

This portfolio shares chart outputs and the research design. The Python and C# source code remains private. [Contact me on LinkedIn](https://www.linkedin.com/in/forman-hossain/) to discuss the tools or the study.
