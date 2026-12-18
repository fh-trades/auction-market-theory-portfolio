# Auction Market Theory

**Forman Hossain** · Nasdaq futures research · [LinkedIn](https://www.linkedin.com/in/forman-hossain/)

When price revisits an area of concentrated trading, does it spend more time there than in a comparable band selected without volume data?

## Live chart · Auction Market Theory for ATAS

![ATAS chart showing live price inside the shaded prior-day volume band and weekly references above it](atas-prior-day-band.png)

The shaded band spans **7304.88 to 7345.13**. The live price is inside it, even as the broader bias reads bearish. The C# indicator maps daily and weekly volume zones and updates the live reading as price moves inside, above or below a zone.

## Earlier prototype · Auction Context Engine

![Nasdaq futures volume profile with the highest concentration near the upper end of the range](nasdaq-profile.png)

I built the Python prototype to estimate volume at each price from five-minute bars and classify the shape of the prior session’s profile. Longer horizontal bars show more estimated volume. This Nasdaq example has a top-heavy profile.

## Proposed study

I plan to compare how many of the next 30 one-minute closes fall inside each zone after entry, using comparison bands of similar location and equal width. These charts illustrate the tools. The study has yet to establish whether the zones explain price persistence.

This portfolio shares chart images only. I keep the Python and C# implementations separate.
