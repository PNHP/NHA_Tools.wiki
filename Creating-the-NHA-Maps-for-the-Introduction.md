* Load a copy of the NHAs into the NHA_CountyIntroMaps_NHA.mxd
* Set any def queries
* Run the modelbuilder script that that makes a temp file and creates map numbers
* set the page query on the tmp_NHACounty layer to match the COUNTY_NAM field in the map series
* labeling properties should be set/changed to $feature.MAP_ID, you need to do this for each class
* remove feature service layer
* change tmp_NHACounty to 'Natural Heritage Area'


