
**CHMv2: Improvements in Global Canopy Height Mapping using DINOv3**
abstract - _Accurate canopy height information is essential for quantifying forest carbon, monitoring restoration and degradation, and assessing habitat structure, yet high-fidelity measurements from airborne laser scanning (ALS) remain unevenly available globally. Here we present CHMv2, a global, meter-resolution canopy height map derived from high-resolution optical satellite imagery using a depth-estimation model built on DINOv3 and trained against ALS canopy height models. Compared to existing products, CHMv2 substantially improves accuracy, reduces bias in tall forests, and better preserves fine-scale structure such as canopy edges and gaps. These gains are enabled by a large expansion of geographically diverse training data, automated data curation and registration, and a loss formulation and data sampling strategy tailored to canopy height distributions. We validate CHMv2 against independent ALS test sets and against tens of millions of GEDI and ICESat-2 observations, demonstrating consistent performance across major forest biomes._
https://doi.org/10.48550/arXiv.2603.06382

https://www.sciencedirect.com/science/article/pii/S003442572300439X?via%3Dihub

Machine learning approaches to forest species classification using spectral analysis [uses U-Net Convolutional Neural Network approach (CNN)] Environmental Monitoring and Assessment (2026) https://doi.org/10.1007/s10661-026-15130-6

Short‐term effects of moderate severity disturbances on forest canopy structure (2023) https://research.fs.usda.gov/download/treesearch/66243.pdf

Machine learning approaches to forest species classification using spectral analysis (march 2026)
https://link-springer-com.proxy.lib.ohio-state.edu/content/pdf/10.1007/s10661-026-15130-6.pdf?utm_source=clarivate&getft_integrator=clarivate

Stand Type Identification Based on Hyperspectral and LiDAR Data (2021)
http://www.linyekexue.net/CN/10.11707/j.1001-7488.20210511

A Neuro-Symbolic Framework for Tree Crown Delineation and Tree Species Classification, Harmon et al 2024
https://doi.org/10.3390/rs16234365

[Individual canopy tree species maps for the National Ecological Observatory Network](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3002700) Weinstein et al 2024
Detailed maps of tree species can be used for forest analysis, biogeographic research and ecosystem monitoring. This study provides individual tree species maps for 24 sites in the United States National Ecological Observatory Network (NEON), covering 80 tree species and 100 million individuals.

"Using over 40,000 individual tree stems as training data, we create landscape-level species predictions for over 100 million individual trees across 24 sites in the National Ecological Observatory Network (NEON). Using hierarchical multi-temporal models fine-tuned for each geographic area, we produce open-source data available as 1 km2 shapefiles with individual tree species prediction, as well as crown location, crown area, and height of 81 canopy tree species."

https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3002700

Data Availability: 
* The predictions, training data crops and shapefiles with predicted training crowns are available at https://zenodo.org/records/10926344. 
* A web visualization is available to preview predictions over RGB imagery: https://visualize.idtrees.org/. 
* A csv file per site was uploaded to Google Earth engine and a public link is available as a FeatureCollection. For example, ‘https://code.earthengine.google.com/?asset=users/benweinstein2010/RMNP ’ is the RMNP, Rocky Mountain National Park, predictions. For more on using NEON data and earth engine, see https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-gee-image-collections. 
* The code used in this manuscript is available both as an archive resource on zenodo (https://zenodo.org/records/10689811) and as a github repository (https://github.com/weecology/DeepTreeAttention).


see also this research group at Univ.Florida = [idtrees.org](https://idtrees.org/)
"Our group works across scale from individual trees to the continent and incorporates a variety of field and remote sensing data including National Ecological Observatory Network (NEON; [neonscience.org](http://neonscience.org/)) and USFS Forest Inventory and Analysis ([fia.fs.fed.us](https://www.fia.fs.fed.us/)).

What we do:
We are combining remote sensing imagery, large scale surveys, and data science methods, to help understand forests at scales from individual trees to entire continents. Our group will contribute to the following advancements"
([Read more about each of these aspects of our work on the Projects page](https://idtrees.org/products)):