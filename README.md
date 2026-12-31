# A-SWAN-SWASH-Coastal-Flood-Forecast-for-Dolphin-Street-Seal-Beach-California
A proof-of-concept flood forecast for Dolphin Street, Seal Beach, California. Two nested SWAN models carry waves across the Southern California Bight, and one-dimensional SWASH simulates run-up on a cross-shore profile. Run-up is added to the astronomical tide and sea surface height anomaly to give a total water level. 
Research code, not an official warning system. The berm crest and beach profile are unsurveyed estimates, and the live forecast has not been independently validated. Do not use it for safety decisions.
NewManual_figures.ipynb = figure 5
swan_d1d2_figures = figures 3 and 4 
Requirements
Python 3 with Jupyter, NumPy, pandas, SciPy, Matplotlib and Requests
SWAN and SWASH, installed separately
Bathymetry from ETOPO 2022 in bathymetry_data/
An internet connection for buoy, tide and wave forecast data
Known limitations
SWAN tends to underpredict long-period swell at the San Pedro buoy.
The December 19 event informed the settings, so it is not an independent test.
Swell travel time is not yet included in the forecast.
Data sources

Coastal Data Information Program (Scripps), NOAA National Data Buoy Center, NOAA CO-OPS, NOAA NCEI (ETOPO 2022) and NOAA GFS-Wave.

Acknowledgements

Thanks to Carson Williams and Jonathan Nash for mentorship and guidance. The notebooks were developed with assistance from Claude (Anthropic).

Author and license

Hamilton Zahn, College of Earth, Ocean, and Atmospheric Sciences, Oregon State University.
