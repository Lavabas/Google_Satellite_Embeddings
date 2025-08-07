# AI-powered Pixels: Visualizing Google’s Satellite Embedding Dataset (2017–2024)
## Overview
Google’s Satellite Embedding Dataset transforms years of Earth observation data into compact, 64-dimensional feature vectors for every 10-meter pixel globally. This powerful dataset dramatically simplifies downstream tasks like image classification, change detection, and land cover mapping.

In this demo, I visualize temporal changes near the Kelani River in Sri Lanka using 3 selected embedding bands from the dataset (A01, A16, A09). A yearly composite image is created for 2017–2024, and then animated to reveal how the region (including river paths) evolves over time.

This animation showcases the potential of this embedding to understand subtle geospatial transformations over time. It also highlights rivers and land features that change slowly, something traditional RGB imagery may struggle with.

## Goal
- Access and visualize the Google Satellite Embedding dataset via Google Earth Engine.
- Animate the yearly changes using selected embedding bands.

## Objective
- I use three selected embedding dimensions as pseudo-RGB bands to create a yearly animation for a location near the Kelani River, Sri Lanka. The result helps visualize subtle changes in land and water bodies over time, such as:
1. River morphology changes
2. Vegetation expansion or degradation
3. Urban sprawl (to a limited extent)


## Dataset: Satellite Embeddings (V1)
- Source: Google Earth Engine
- Name: GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL
- Coverage: 2017–2024
- Resolution: 10 meters
- Dimensions: 64 embedding axes per year

### These embeddings are extracted using a contrastive learning model trained over a large corpus of satellite imagery. Each image summarises a full year's worth of satellite data for a single location.

## Tools and Libraries
1. Python with matplotlib, imageio, and geemap
2. Google Earth Engine Python API
3. cartoee (via geemap) for advanced GEE image rendering in Python
4. ffmpeg for MP4 conversion
   
## References
1. Google Earth Team. (2024). AI-powered Pixels: Introducing Google’s Satellite Embedding Dataset Valerie Pasquarella (Research Scientist) and Emily Schechter (Product Manager), Google
2. Original Code Base by: Mir Md Tasnim Alam
   Adapted and extended for Sri Lanka river morphodynamics visualization by Lavanya Baskaran
