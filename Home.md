# **1. Introduction**
The CLAD Hex Environmental Linkage (CHEL) dataset is a geospatial resource created to enable robust linkage between environmental exposures and individual health data across the continental United States. Built on a scalable hexagonal grid architecture, CHEL addresses critical spatial data challenges by replacing traditional political boundaries with geometrically uniform units, thereby improving reproducibility and analytical consistency in environmental health research.

CHEL was developed by the Center for Linkage and Acquisition of Data (CLAD) as part of its mission to expand the environmental data available to the All of Us Research Program. The dataset integrates multiple data sources, harmonized through a consistent spatial framework and aggregation protocol.

---

# **2. Purpose and Use Cases**
CHEL serves three primary purposes:

- **Integration:** Provide a linkage-ready dataset aligning environmental exposures with health outcomes across spatial and temporal scales.  
- **Harmonization:** Standardize data inputs and transformations to allow consistent comparison across geographies.  
- **Privacy Preservation:** Enable spatial analyses without exposing identifiable geographic features such as tracts or ZIP codes.

**Key use cases include:**

- Studying spatial disparities in environmental burden.  
- Linking exposure surfaces to electronic health records.  
- Modeling cumulative impacts using aggregated indicators.

---

# **3. Spatial Framework and Grid Selection**
CHEL adopts the Uber H3 hierarchical hexagonal grid system, selecting **resolution 3 (Hex3)** as the primary spatial unit.

Approximate properties:

- **Edge length:** ~59.8 km  
- **Area:** ~12,000 km²  

**Reasons H3 is preferred over ZIP codes or census tracts:**

- **Equidistance:** Each hex has six equally spaced neighbors.  
- **Contiguity:** H3 grids are fully contiguous and globally scalable.  
- **Topological integrity:** Avoids corner-adjacency issues common in square grids.  
- **Aesthetics:** Hex grids are visually intuitive and approximate circular diffusion processes.

---

# **4. Addressing the Modifiable Areal Unit Problem (MAUP)**
MAUP introduces statistical bias due to arbitrary spatial aggregation. CHEL mitigates:

- **Scale Effect:** Multi-resolution hex levels allow scale sensitivity analyses.  
- **Zoning Effect:** Uniform H3 tessellation reduces variation from boundary alignment.

By decoupling data from administrative units, CHEL improves stability and reproducibility of spatial analyses.

---

# **5. CHEL Aggregation Methodology**
CHEL supports multiple aggregation types:

- **Area-Weighted Population Counts**  
- **Population-Weighted Means**  
- **Area-Weighted Means**  
- **Ranks**  
- **Sums of Ranks**  
- **Ranks of Sums of Ranks**

### **Aggregation Process**
1. Iterate over each hexagon.  
2. Identify intersecting census tracts.  
3. Calculate overlap area for each tract.  
4. Derive weights based on area or population.  
5. Apply aggregation formula to compute hex-level values.

This ensures reproducible transformation of tract-based data into hex format.

---

# **6. Indicator Framework**
Indicators are grouped into three core modules (plus climate):

### **Environmental Burden**
Ozone, PM2.5, diesel particulate matter, hazardous sites, recreational access, etc.

### **Social Vulnerability**
Poverty, unemployment, renter status, internet access, language proficiency, etc.

### **Health Vulnerability**
Asthma, diabetes, coronary heart disease, poor mental health, etc.

### **Climate Vulnerability**
Wildfire, heat, etc.

Indicators follow:

- Public availability  
- Known relevance to health disparities  
- Normalization via percentile ranking (some binary flags)

---

# **7. Data Quality and Validation**
CHEL uses two QA/QC pillars:

### **QUAC (Quality Assurance/Control)**
- Column validation  
- Geometry consistency  
- Null and population sum checks  

### **VIBE (Visual Inspection Base Evaluation)**
- GIS visual inspection  
- Comparison to reference datasets (e.g., PLACES)  
- Verification of attribute and geometry rendering  

These checks ensure accurate representation of tract data in hex format.

---

# **8. Integration with Health and Environmental Datasets**
CHEL is designed for integration with:

- Electronic Health Records (EHRs)  
- Remote sensing exposure models  
- Survey-based demographic datasets  
- Climate and environmental gridded datasets  

Population-weighted and area-weighted approaches support harmonization into a common spatial unit.

---

# **9. Example Calculations and Visualization**
Example: **Hex-level asthma burden**

1. Identify tracts overlapping each hex.  
2. Retrieve asthma prevalence.  
3. Weight by population overlap.  
4. Compute weighted mean.

Visualization tools include:

- QGIS  
- Web-based map platforms  
- Bivariate maps  
- Temporal animations

---

# **10. Technical Limitations and Considerations**
Limitations include:

- Coarse resolution at Hex3 may miss neighborhood-scale variation.  
- Tract-to-hex interpolation adds uncertainty near borders.  
- Data gaps in certain regions (tribal lands, territories).  
- Static grid does not follow natural landscape features.

Users should consider alternative resolutions and robustness analysis.

---

# **11. Future Directions**
Planned enhancements include:

- Integration of dynamic indicators (e.g., pollution time-series)  
- Support for smaller hex levels (Hex4, Hex5)  
- Downscaling algorithms for census variables  
- Simulation studies on spatial misclassification  

---

# **12. Glossary**
- **CHEL:** CLAD Hex Environmental Linkage  
- **H3:** Hexagonal Hierarchical Spatial Index  
- **MAUP:** Modifiable Areal Unit Problem  
- **QUAC:** Quality Assurance and Control  
- **VIBE:** Visual Inspection Base Evaluation  

---

# **13. References**
- Centers for Disease Control and Prevention and Agency for Toxic Substances Disease Registry. 2024 Environmental Justice Index. https://atsdr.cdc.gov/place-health/php/eji/eji-technical-documentation.html
- Hansen, K. A. (2022). *Toward Precise Statistical Inference in Spatial Environmental Epidemiology*.  
- Birch, C. P. D., et al. (2007). *Rectangular and hexagonal grids in ecology*.  
- Sahr, K. (2011). *Hexagonal DGGS for geospatial computing*.  
- Wong, D. W. S. (2004). *The Modifiable Areal Unit Problem (MAUP)*.  
- CDC PLACES Program.  
- U.S. EPA AirToxScreen and NATA databases.
