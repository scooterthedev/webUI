# Peyto Glacier 2017 lidar DTM (1 m)

`peyto-2017-1m-dtm.tif` is used by `viewer3d.html` as extra 1 m terrain around Peyto Glacier, Banff National Park.

**Source:** `Version_02/Geospatial/DEMs_coregistered/Master-2017.tif` from Pradhananga, D., Pomeroy, J., Aubry-Wake, C., Munro, D., Shea, J., Demuth, M., Kirat, N., Menounos, B., Mukherjee, K. (2020). *Hydrometeorological, glaciological and geospatial research data from the Peyto Glacier Research Basin in the Canadian Rockies.* Version 02. Federated Research Data Repository. https://doi.org/10.20383/101.0259

**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/

**Changes made here:**
- Reprojected from WGS 84 / UTM 11N (EPSG:32611) to NAD83(CSRS) / Canada Atlas Lambert (EPSG:3979) on the NRCan HRDEM 1 m grid, bilinear resampling. WGS 84 and NAD83(CSRS) are treated as identical (about 1 m apart here).
- Heights rounded to 1 cm. Heights were already orthometric: they agree with NRCan MRDEM-30 to about 1 m on stable rock slopes.
- Written as a cloud-optimised GeoTIFF: float32, 512 x 512 tiles, DEFLATE with the floating-point predictor, nodata -32767, overviews 2 to 16.

The glacier surface is from September 2017; the ice has thinned and retreated since then, so it sits above the 2025 imagery near the glacier tongue.
