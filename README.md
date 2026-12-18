# Auction Market Theory

**Forman Hossain** · Futures market research · [LinkedIn](https://www.linkedin.com/in/forman-hossain/)

**When Nasdaq futures revisit a price range where trading was heavy, do they spend more time there than in a comparable range chosen without volume data?**

I built two tools to study this question. A Python prototype estimates where trading concentrated during the previous session. A C# indicator for ATAS shows how live prices move relative to daily and weekly volume zones.

The charts below show what the tools can measure. The proposed study below would test whether prior volume helps explain how long price stays in a zone.

## Reading a live market revisit

![ATAS chart with the current price inside a shaded prior-day band and weekly reference levels above it](atas-prior-day-band.png)

In this ATAS snapshot, the broader market bias reads **bearish**, yet the current price is **inside the prior-day band from 7,304.88 to 7,345.13**. Those observations answer different questions. The bias describes direction. The band shows where the market is trading relative to earlier activity.

The indicator updates as price moves above, inside or below the band. For a market review, I can use those changes to distinguish a brief crossing from a sustained return. A single snapshot cannot tell me which will follow.

## Estimating where volume concentrated

![Nasdaq futures volume profile with the longest horizontal bars near the top of the session range and a peak at 26,830.29](nasdaq-profile.png)

I built **Auction Context Engine**, the earlier Python prototype, to estimate volume by price from five-minute bars and classify the shape of each session’s profile.

In this Nasdaq example, longer bars indicate more estimated volume. The peak sits near the upper end of the range at **26,830.29**, while the displayed price is **26,825.50**. That puts price 4.79 points below the estimated peak. The chart gives a reference level for tracking a return, while the likelihood of a return remains an open question.

Five-minute bars summarize trades across a range of prices. The profile is therefore an estimate of how volume was distributed within each bar. The two charts show separate examples.

## Proposed study of price persistence

The central challenge is choosing a fair comparison. A wider band gives price more room to stay inside, and a quiet period may produce more closes inside any band. I would address both effects before attributing a difference to volume.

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
