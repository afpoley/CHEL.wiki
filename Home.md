CLAD Hex Environmental Linkage (CHEL) Dataset
1. Introduction


The CLAD Hex Environmental Linkage (CHEL) dataset is a geospatial resource created to enable robust linkage between environmental exposures and individual health data across the continental United States. Built on a scalable hexagonal grid architecture, CHEL addresses critical spatial data challenges by replacing traditional political boundaries with geometrically uniform units, thereby improving reproducibility and analytical consistency in environmental health research.
CHEL was developed by the Center for Linkage and Acquisition of Data (CLAD) as part of its mission to expand the environmental data available to the All of Us Research Program. The dataset integrates multiple data sources, harmonized through a consistent spatial framework and aggregation protocol.
2. Purpose and Use Cases


CHEL serves three primary purposes:
Integration: Provide a linkage-ready dataset aligning environmental exposures with health outcomes across spatial and temporal scales.
Harmonization: Standardize data inputs and transformations to allow consistent comparison across geographies.
Privacy Preservation: Enable spatial analyses without exposing identifiable geographic features such as tracts or ZIP codes.
Key use cases include:
Studying spatial disparities in environmental burden.
Linking exposure surfaces to electronic health records.
Modeling cumulative impacts using aggregated indicators.


3. Spatial Framework and Grid Selection
CHEL adopts the Uber H3 hierarchical hexagonal grid system, selecting resolution 3 (Hex3) as the primary spatial unit. Each hexagon has an edge length of approximately 59.8 km and an area of about 12,000 km². H3 was chosen over ZIP codes or census tracts for several reasons:
Equidistance: Each hex has six equally spaced neighbors.
Contiguity: Unlike ZIP codes, H3 grids are fully contiguous and globally scalable.
Topological Integrity: Hexes avoid corner-adjacency issues common in square grids.
Aesthetics and Interpretation: Hex grids are visually intuitive, approximating circular diffusion processes.


4. Addressing the Modifiable Areal Unit Problem (MAUP)
MAUP refers to the statistical bias introduced by arbitrary spatial aggregation. CHEL mitigates both components:
Scale Effect: CHEL supports multi-resolution hex levels, enabling scale sensitivity analyses.
Zoning Effect: Uniform H3 tessellation reduces variation due to boundary alignment.
By decoupling data from administrative units, CHEL enhances the stability and reproducibility of spatial analyses.


5. CHEL Aggregation Methodology
CHEL supports multiple aggregation methods to allow flexibility in spatial summarization:
Area Weighted Population Counts
Population Weighted Means
Area Weighted Means
Ranks
Sums of Ranks
Ranks of Sums of Ranks
Aggregation Process
Iterate over each hexagon.
Identify intersecting census tracts.
Calculate overlap area for each intersecting tract.
Derive weights based on area or population.
Apply aggregation formula to derive hex-level value.
This process enables reproducible transformation of tract-based data into hex format.


6. Indicator Framework
CHEL's indicator structure mirrors best practices in cumulative impact assessment, categorizing indicators into three modules:
Environmental Burden: Ozone, PM2.5, diesel particulate matter, hazardous sites, recreational access, etc.
Social Vulnerability: Poverty, unemployment, renter status, internet access, language proficiency, etc.
Health Vulnerability: Asthma, diabetes, coronary heart disease, poor mental health, etc.
Climate Vulnerability: Wildfire, Heat etc
Each indicator is selected based on:
Public data availability
Known relevance to health disparities
Indicators are normalized via percentile ranking, with some (e.g., health flags) represented as binary top-tertile values.
7. Data Quality and Validation
CHEL incorporates robust QA/QC practices under two core components:
QUAC (Quality Assurance/Control)
Column validation
Geometry consistency
Null and population sum checks
VIBE (Visual Inspection Base Evaluation)
Visual inspection in GIS
Comparison against known datasets (e.g., PLACES)
Attribute and geometry rendering verification
These checks ensure that aggregated hex values accurately represent their constituent tracts.
8. Integration with Health and Environmental Datasets
CHEL is designed for integration with:
Electronic Health Records (EHRs)
Remote sensing-based exposure models
Survey-based demographic data
Existing gridded datasets (e.g., climate surfaces)
Through population-weighted and area-weighted methods, CHEL supports transformation of diverse spatial datasets into a common analytical unit.
9. Example Calculations and Visualization
A typical CHEL calculation for hex-level asthma burden might proceed as follows:
For each hex, identify overlapping tracts.
Retrieve asthma prevalence estimates.
Weight by population overlap.
Compute weighted mean.
Visualizations are rendered in QGIS or web platforms, supporting choropleths, bivariate maps, and temporal animations.
10. Technical Limitations and Considerations
CHEL, while powerful, has limitations:
Coarse resolution at Hex3 may obscure micro-environmental patterns.
Tract-to-hex interpolation introduces uncertainty in border areas.
Data availability gaps in some regions (e.g., tribal lands, territories).
Static grid alignment does not follow natural boundaries (rivers, highways).
Researchers are encouraged to conduct robustness checks using alternative resolutions or boundary-free models.
11. Future Directions
CLAD is pursuing several enhancements:
Incorporation of dynamic indicators (e.g., air pollution time series).
Deployment of finer resolution hex levels (e.g., Hex4 or Hex5).
Development of downscaling algorithms for census variables.
Simulation studies on spatial misclassification and measurement error.
12. Glossary
CHEL: CLAD Hex Environmental Linkage
H3: Hexagonal Hierarchical Spatial Index
MAUP: Modifiable Areal Unit Problem
QUAC: Quality Assurance and Control
VIBE: Visual Inspection Base Evaluation
13. References
Hansen, K. A. (2022). Toward Precise Statistical Inference in Spatial Environmental Epidemiology. UC San Diego.
Birch, C. P. D., et al. (2007). Rectangular and hexagonal grids used for observation, experiment, and simulation in ecology. Ecological Modelling.
Sahr, K. (2011). Hexagonal Discrete Global Grid Systems for Geospatial Computing.
Wong, D. W. S. (2004). The Modifiable Areal Unit Problem (MAUP). Springer.
Centers for Disease Control and Prevention. PLACES Project.
U.S. EPA AirToxScreen and NATA databases.

