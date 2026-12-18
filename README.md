# Auction Market Theory

**Forman Hossain** · Futures market research · [LinkedIn](https://www.linkedin.com/in/forman-hossain/)

The first chart shows **E-mini S&P 500 futures (ES)** in ATAS. The second shows **E-mini Nasdaq-100 futures (NQ)** in a Python volume profile. Each illustrates a different tool and market.

The proposed study focuses on **NQ**. When price revisits a high-volume zone, does it spend more time there than in a comparable band chosen without volume data?

## ES | E-mini S&P 500 futures in ATAS

![ES futures in ATAS with price inside a shaded prior-day band and weekly reference levels above it](atas-prior-day-band.png)

I built a C# indicator for ATAS to track live prices against daily and weekly volume zones. In this ES snapshot, the broader market bias reads **bearish**, yet the current price is **inside the prior-day band from 7,304.88 to 7,345.13**. Those observations answer different questions. The bias describes direction. The band shows where the market is trading relative to earlier activity.

The indicator updates as price moves above, inside or below the band. For a market review, I can use those changes to distinguish a brief crossing from a sustained return. A single snapshot cannot tell me which will follow.

## NQ | E-mini Nasdaq-100 futures volume profile in Python

![NQ futures volume profile with the longest horizontal bars near the top of the session range and a peak at 26,830.29](nasdaq-profile.png)

I built **Auction Context Engine**, the earlier Python prototype, to estimate volume by price from five-minute bars and classify the shape of each session’s profile.

In this NQ example, longer bars indicate more estimated volume. The peak sits near the upper end of the range at **26,830.29**, while the displayed price is **26,825.50**. That puts price 4.79 points below the estimated peak. The chart gives a reference level for tracking a return, while the likelihood of a return remains an open question.

Five-minute bars summarize trades across a range of prices. The profile is therefore an estimate of how volume was distributed within each bar.

## Proposed study of price persistence in NQ futures

I would compare NQ entries into high-volume zones with entries into matched bands in the same market. The ES chart above illustrates the indicator only. A wider band gives price more room to stay inside, and a quiet period may produce more closes inside any band. I would address both effects before attributing a difference to volume.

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
