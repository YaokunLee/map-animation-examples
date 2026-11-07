# 50 years of global GDP on a map

[Watch the 15-second film and read the illustrated Studio tutorial](https://map-animation.com/guides/animate-global-gdp-history).

The film compares annual GDP shares for North America, Europe & Central Asia, East Asia & Pacific, and the rest of the world over 1976–2025.

## Calculate comparable shares

Use World Bank WDI indicator `NY.GDP.MKTP.CD` and the aggregate codes `WLD`, `NAC`, `ECS`, and `EAS`.

For each year, divide a region's GDP by the world total and multiply by 100. Calculate the rest of the world from the unrounded residual. Validate the year coverage and check that the four shares sum to 100% before display rounding.

The metric is nominal GDP in current US dollars. Prices and exchange rates affect the comparison.

## Map encoding

Map colors identify the regions. Circles encode the quantities: a Studio Point highlight draws the circle, and a centered Label displays its name and percentage. The marker locations are illustrative.

For percentage share `s`, use:

```text
radius = 126 × sqrt(s / 40) pixels
```

This makes circle area proportional to GDP share. Use the same formula for all four circles and hide the decorative ripple layer.

## Synchronize the timeline

Keep all 50 annual observations when speeding the film up. Round cumulative frame boundaries, then switch the old and new labels at the encoder's integer-microsecond frame time. Check the transition frames as well as the chapter holds.

## Sources

- [World Bank GDP indicator](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD)
- [World Bank annual aggregate data](https://api.worldbank.org/v2/country/WLD;NAC;ECS;EAS/indicator/NY.GDP.MKTP.CD?date=1976:2025&format=json&per_page=300)
- [Natural Earth country boundaries](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/50m-admin-0-countries/)

[Map Animation Studio](https://map-animation.com/) · [More map animation guides](https://map-animation.com/guides)
