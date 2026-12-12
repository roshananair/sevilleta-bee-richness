# Drivers of Bee Richness at the Sevilleta National Wildlife Refuge, New Mexico

**Author**: [Roshan Andres Nair](https://github.com/roshananair)

**[MEDS Portfolio](https://roshananair.github.io/posts.html)**

## About

This project models how Winter climate (November-March) and aridland ecosystems shape family-level native bee species richness across 18 years of collection (2002-2019) at the Sevilleta National Wildlife Refuge (SNWR) in central New Mexico. Sevilleta LTER bee trap collections are paired with 800-metre PRISM climate records to evaluate how different bee lineages respond to climatic stressors, temporal trends, and ecosystem types/transitions.

## Repository Structure

 - sevilleta-bee-richness/
     - SEVLTER_bee_richness.qmd                                 | Analysis & Narrative
     - README.md                                                | Project Overview
     - SNWR_Socorro_IMG_3922.jpg                                | SNWR CC Image
     - data/
        - SEVBeeData2002-2019_revised2023-07-19.csv             | SEV LTER Bee Collection Data
        - SEVBeeSpeciesList2002-2019_revised2023-07-19.csv      | SEV LTER Bee Species List
     - prism_monthly/                                           | PRISM Climate Raster Files, Downloaded by SEVLTER_bee_richness.qmd


## Data
### Datasets

1. **SEV LTER Bee Dataset (SEVBeeData2002-2019_revised2023-07-19.csv & SEVBeeSpeciesList2002-2019_revised2023-07-19.csv):** Monthly passive funnel-trap bee collections (March - October, 2002-2019) from 3 main Sevilleta National Wildlife Refuge ecosystems: Plains Grassland (B), Chihuahuan Desert Shrubland (C), and Desert Grassland (G). Bee collection data is paired with a taxonomic list that identifies family, genus, species, and species codes for bees collected at the SEV LTER site.
2. **PRISM Raster Climate Data (ppt & tmax):** Monthly 800-metre spatial resolution total precipitation (ppt) and mean maximum temperature (tmax) rasters from 2001-2019. Site-level monthly values were extracted at the coordinates of each SEV LTER study site and aggregated across the November-March Winter window, preceding Spring/Summer bee emergences.

### Data Access

1. [**SEV LTER Bee Collections & Species List**](https://doi.org/10.6073/pasta/5a007cc78cf32244cb8a812f5be2ef60): LTER bee collection and species list .csv files downloaded from the Environmental Data Initiative (EDI) Data Portal: Bee species abundance and composition in three ecosystem types at the Sevilleta National Wildlife Refuge, New Mexico, USA. 
2. [**PRISM Climate Rasters**](https://prism.oregonstate.edu/): Monthly 800-metre ppt (precipitation) and tmax (maximum temperature) rasters downloaded programmatically into a local directory using the prism package from the PRISM Climate Group at Oregon State University. 

## References
### Datasets

1. **PRISM Climate Group, Oregon State University.** (2001–2019). *PRISM Gridded Climate Data (800 metre Monthly Total Precipitation [ppt] and Mean Maximum Temperature [tmax])*. Oregon State University. <https://prism.oregonstate.edu/> (Accessed December 2026).
2. **Wright, K. W., Kazenel, M. R., Bettinelli, J., Griswold, T. L., McLellan, J., Whitney, K. D., & Rudgers, J. A.** (2023). *Bee species abundance and composition in three ecosystem types at the Sevilleta National Wildlife Refuge, New Mexico, USA ver 7*. Environmental Data Initiative. <https://doi.org/10.6073/pasta/5a007cc78cf32244cb8a812f5be2ef60> (Accessed December 2026).

### Literature Cited

1. **Danforth, B. N., Minckley, R. L., Neff, J. L., & Fawcett, F.** (2019). *The Solitary Bees: Biology, Evolution, Conservation*. Princeton University Press. <https://doi.org/10.2307/j.ctvd1c929>
2. **Kazenel, M. R., Wright, K. W., Bettinelli, J., Griswold, T. L., Whitney, K. D., & Rudgers, J. A.** (2020). Predicting changes in bee assemblages following state transitions at North American dryland ecotones. *Scientific Reports*, 10, 708. <https://doi.org/10.1038/s41598-020-57553-2>
3. **Minckley, R. L., Cane, J. H., & Kervin, L.** (2000). Origins and ecological consequences of pollen specialization among desert bees. *Proceedings of the Royal Society B: Biological Sciences*, 267(1440), 265–271. <https://doi.org/10.1098/rspb.2000.0996>
4. **Orr, M. C., Hughes, A. C., Chesters, D., Pickering, J., Zhu, C.-D., & Asher, J. S.** (2021). Global patterns and drivers of bee distribution. *Current Biology*, 31(3), 451–458.e4. <https://doi.org/10.1016/j.cub.2020.10.053>
5. **Smith, C., Bachelder, N., Russell, A. L., Morales, V., Mosher, A. R., & Seltmann, K. C.** (2025). Pollen specialist bee species are accurately predicted from visitation, occurrence and phylogenetic data. *Oecologia*, 207(1), 13. <https://doi.org/10.1007/s00442-024-05653-5>