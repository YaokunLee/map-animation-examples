# Map Animation Studio examples

Worked examples for creating map videos with [Map Animation Studio](https://map-animation.com/), a browser-based editor with scenes, a visual timeline, region highlights, camera controls, and MP4 export.

This repository is maintained by the product's author. It collects public examples, data references, and workflow notes. The editor is a hosted product with free and paid plans. Editing requires an account.

## Examples

| Example | What it teaches | Walkthrough |
| --- | --- | --- |
| [EU membership through time](examples/eu-membership.md) | Keep earlier members visible, highlight an accession cohort, and hide the UK's layers at withdrawal. | [Full tutorial](https://map-animation.com/guides/animate-eu-membership-history) |
| [How the U.S. became 50 states](examples/us-statehood.md) | Group historical dates into chapters and move the camera between the contiguous states, Alaska, and Hawaii. | [Full tutorial](https://map-animation.com/guides/animate-us-statehood-history) |
| [50 years of global GDP](examples/global-gdp.md) | Encode GDP shares as circle areas and synchronize values with annual captions. | [Full tutorial](https://map-animation.com/guides/animate-global-gdp-history) |

## A reusable workflow

1. Define the event or statistic and cite its source.
2. Prepare the country or state geometry and describe the boundary vintage.
3. Choose a consistent color palette and a fixed visual scale.
4. Arrange scenes and actions on the timeline.
5. Check state counts, percentages, labels and transition frames against the data.
6. Preview the complete sequence and export a video with map attribution.

Historical membership examples use modern outlines. For GDP, this repository uses nominal GDP in current US dollars, which is affected by price and exchange-rate changes.

## Reproducible notebook

The [GDP coverage notebook](https://github.com/YaokunLee/map-animation-examples/blob/main/examples/wdi-missing-years.ipynb) uses World Bank data and runnable Python to check how missing country-years should appear in an animated map. [Download the executed notebook](https://yaokunlee.github.io/map-animation-examples/notebooks/wdi-missing-years.ipynb) to try the same check on another series.

## Try the editor

- [Watch the examples and open their editable templates](https://map-animation.com/#examples)
- [Read the Studio guides](https://map-animation.com/guides)
- [Create a map animation](https://map-animation.com/studio)

The videos use MapTiler / OpenStreetMap maps and retain attribution in the exported frame. Geographic and statistical data sources are listed with each example.
