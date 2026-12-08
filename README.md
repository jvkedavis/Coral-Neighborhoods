# Coral Neighborhoods

[Explore the interactive ArcGIS StoryMap](https://storymaps.arcgis.com/stories/fbbabf607f4947c5999aa09ff5f3a20b)

Coral Neighborhoods compares benthic community composition, coral polygon morphology, and fine-scale spatial patterns in the Lagoon and Back Reef study plots at Moore Reef on the Great Barrier Reef.

## GIS workflow

- Merged and standardised mapped benthic polygons derived from underwater orthomosaics.
- Summarised relative benthic cover and compared coral polygon area and perimeter-to-area ratios.
- Used polygon centroids to examine nearest-neighbour distances and spatial organisation.

The StoryMap presents the study maps, figures, results, and interpretation. The comparison describes the two sampled plots, with one plot per habitat.


## R and Quarto analysis

- [Quarto source](Coral_Neighborhoods_v3.qmd)
- [Rendered HTML report](Coral_Neighborhoods_v3.html) — download the file and open it in a browser to view the embedded figures and results.

The Quarto report uses R and `tidyverse` to summarise the ArcGIS Pro exports, compare the two plots, and generate the analysis figures. To rerender it, place the paired Lagoon (`LA_`) and Back Reef (`BA_`) CSV exports in a `data/` folder alongside the Quarto file. The script expects the suffixes `Composition`, `Morphology_Clean`, `Morphology_Ecological`, `Coral_Analysis`, `Coral_Centroids`, and `NN_Revised`.

Run `quarto render Coral_Neighborhoods_v3.qmd` from the repository root with R, Quarto, and `tidyverse` installed. The ArcGIS exports are not included here.
