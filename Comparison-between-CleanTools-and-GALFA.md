# Comparison between cleantools and GALFA

## Overview
This page serves to organize my thoughts/results in the comparisons between my ALFALFA deconvolution
routine cleantools and the one used by the GALFA-HI project.

## Comparison Sample
There are a few of HI-large galaxies that are (potentially) in both samples:


|Galaxy  |Grid     |V_HI          |D_HI        |D_25        | In DR1-S?  |    VLA?   |
|--------|  -------|--------------|------------|------------|------------|-----------|
|UGC 5288| 0948+07 |  554.2 km/s  |    7.4'    |    1.1'    |   **yes**  | AZ108 (C) |
|        | 0948+09 |  557.9 km/s  |    7.1'    |    1.1'    |            |           |
|        | 0956+07 |  558.5 km/s  |    7.4'    |    1.1'    |            |           |
|        | 0956+09 |  557.3 km/s  |    6.5'    |    1.1'    |            |           |
|Sex. B  | 0956+05 |  300.6 km/s  |   12.0'    |    2.2'    |   **yes**  | AM561 (C) |
|(U 5373)| 1004+05 |  300.5 km/s  |   11.7'    |    2.2'    |            | AH753 (D) |
|Peg. DIG| 2332+15 | -184.4 km/s  |    8.1'    |    5.0'    |     no     |   *N/A*   |
|(U12613)| 2324+15 |  -184.1 km/s |   7.3''    |    5.0'    |            |           |
|UGC 4115| 0756+15 |  342.5 km/s  |    6.7'    |    1.9'    |   **yes**  | AP216 (C) |
|        |         |              |            |            |            | AC284 (D) |
|UGC 1249| 0148+27 |  332.1 km/s  |   11.6'    |    8.0'    |     no     |   *N/A*   |
|UGC 1256| 0148+27 |  425.5 km/s  |   14.5'    |    7.2'    |     no     |   *N/A*   |
|UGC 1501| 0202+29 |  193.9 km/s  |   10.6'    |    6.8'    |     no     |   *N/A*   |
|UGC 2455| 0300+25 |  372.9 km/s  |    9.8'    |    3.7'    |     no     |   *N/A*   |

This list notably excludes M 33.  Of the eight galaxies listed in the above table, the comparison is 
probably best done using the first three (UGC 5288, UGC 5373, and UGC 12613).  These galaxies have 
measurements in multiple ALFALFA cubes and can provide better constraints on systematic.  I have GALFA-HI
maps for:
 * UGC 5288 (full and custom)
 * UGC 4115
 * Sextans B (UGC 5373)

## Comparison Approach
I am not entirely sure what kind of comparisons need to be done.  I have been working with the UGC 5288
data, but it seems like the different velocity resolutions (~5 km/s for ALFALFA, ~0.7 km/s for GALFA-HI)
will cause a problem because the GALFA-HI maps will have lower noise when the channels are combined.  I 
also have a problem with the units since I suspect that the GALFA-HI data are in brightness temperatures. 

_Update:_  I think a comparison of radial profiles from ALFALFA, GALFA-HI, and the VLA (full and reduced 
resolutions) will probably be my best bet for a comparison.  Beyond radial profiles, maybe looking at the 
overall shapes of the isophots, especially at 10^20^ atoms cm^-2^, might be beneficial as well.  

I also cannot figure out what the best way to compare the maps is, barring the velocity resolution 
differences.  I have tried subtraction and ratio-ing but I am not really happy with either.  I think what
makes the problem even worse is the (perceived?  real?) units mis-match.

_Update:_  The units mis-match is real.  It seems that the GALFA-HI team left everything in brightness 
temperature.  So, the comparison will inherently be a
little hand-wave-y.  

## Results
### UGC 5288
![UGC 5288](https://fornax.phys.unm.edu/astro/trac/attachment/wiki/GALFAComp/methods2.png)

 * Red - ALFALFA + !CleanTools
 * Green - GALFA-HI
 * Blue - VLA C-configuration - [AZ108](https://archive.nrao.edu/archive/ArchiveQuery?QUERY_ID=9999&QUERY_MODE=Prepare+Download&PROTOCOL=HTML&SORT_PARM=Starttime&SORT_ORDER=Asc&LOCKMODE=PROJECT&SITE_CODE=AOC&DBHOST=CHEWBACCA&PROJECT_CODE=AZ108&OBSERVER=&TELESCOPE=ALL&TIMERANGE1=&TIMERANGE2=&PASSWD=&QUERYTYPE=ARCHIVE&Submit=Submit+Query)
   * diamonds - 4.0' x 3.7' restore beam
     * CELLSIZE: 60
     * UVTAPER: 0.56 0.65
     * UVRANGE: 0 1.31
   * squares - 20.7" x 17.5" restore beam

The above figure shows the semi-major axis size of the four data sets at different column densities.  At high column densities (> 7x10^19^ atoms cm^-2^), all four data sets are in agreement.  For column densities less than ~5x10^19^ atoms cm^-2^, however, the ALFALFA data set more closely traces the VLA data at a similar spatial resolution.  It is not until column densities less than ~5x10^18^ atoms cm^-2^ before the ALFALFA and VLA begin to diverge.  This divergence is most likely related to truncation/poor sampling in the secondary and lower-order coma lobes.

### UGC 4115
![UGC 4115](https://fornax.phys.unm.edu/astro/trac/attachment/wiki/GALFAComp/methods3.png)

 * Red - ALFALFA + !CleanTools
 * Green - GALFA-HI
 * Blue -[VLA C- and D-configurations - [AP216](https://archive.nrao.edu/archive/ArchiveQuery?QUERY_ID=9999&QUERY_MODE=Prepare+Download&PROTOCOL=HTML&SORT_PARM=Starttime&SORT_ORDER=Asc&LOCKMODE=PROJECT&SITE_CODE=AOC&DBHOST=CHEWBACCA&PROJECT_CODE=AP216&OBSERVER=&TELESCOPE=ALL&TIMERANGE1=&TIMERANGE2=&PASSWD=&QUERYTYPE=ARCHIVE&Submit=Submit+Query); [AC284](https://archive.nrao.edu/archive/ArchiveQuery?QUERY_ID=9999&QUERY_MODE=Prepare+Download&PROTOCOL=HTML&SORT_PARM=Starttime&SORT_ORDER=Asc&LOCKMODE=PROJECT&SITE_CODE=AOC&DBHOST=CHEWBACCA&PROJECT_CODE=AC284&OBSERVER=&TELESCOPE=ALL&TIMERANGE1=&TIMERANGE2=&PASSWD=&QUERYTYPE=ARCHIVE&Submit=Submit+Query)
   * diamonds - 4.3' x 3.6' restore beam
     * CELLSIZE: 60
     * UVTAPER: 0.65 0.56
     * UVRANGE: 0 1.31
   * squares - 36.9" x 29.8" restore beam

This galaxy is similar to UGC 5288 in the sense that at high column densities (> 7x10^19^ atoms cm^-2^), all four data sets are in agreement.  In addition, only the ALFALFA data set more closely traces the VLA data at a similar spatial resolution for column densities less ~5x10^19^ atoms cm^-2^.

### Sextans B
![Sextans B](https://fornax.phys.unm.edu/astro/trac/attachment/wiki/GALFAComp/methods4.png)

 * Red - ALFALFA + !CleanTools
 * Green - GALFA-HI
 * Blue - VLA C- and D-configurations - [AM561](https://archive.nrao.edu/archive/ArchiveQuery?QUERY_ID=9999&QUERY_MODE=Prepare+Download&PROTOCOL=HTML&SORT_PARM=Starttime&SORT_ORDER=Asc&LOCKMODE=PROJECT&SITE_CODE=AOC&DBHOST=CHEWBACCA&PROJECT_CODE=AM561&OBSERVER=&TELESCOPE=ALL&TIMERANGE1=&TIMERANGE2=&PASSWD=&QUERYTYPE=ARCHIVE&Submit=Submit+Query); [AH753](https://archive.nrao.edu/archive/ArchiveQuery?QUERY_ID=9999&QUERY_MODE=Prepare+Download&PROTOCOL=HTML&SORT_PARM=Starttime&SORT_ORDER=Asc&LOCKMODE=PROJECT&SITE_CODE=AOC&DBHOST=CHEWBACCA&PROJECT_CODE=AH753&OBSERVER=&TELESCOPE=ALL&TIMERANGE1=&TIMERANGE2=&PASSWD=&QUERYTYPE=ARCHIVE&Submit=Submit+Query)
   * diamonds - 4.0' x 3.7' restore beam
     * CELLSIZE: 60
     * UVTAPER: ? ?
     * UVRANGE: 0 1.31
   * squares - 35.1" x 25.6" restore beam

Unlike UGC 4115 and UGC 5288, we see that the GALFA-HI data for Sextans B is better agreement with the 
resolution-matched VLA data than the ALFALFA data.  In particular, the ALFALFA data displays noticeable stripping north and south of the main body of the galaxy.  The comparison with the local effective beam models for this galaxy, however, do not show similar stripping.  The effects of the stripping on the derived size is most evident in the semi-major axis sizes of isophots below ~2x10^19^ atoms cm^-2^ to be more extended relative to the GALFA-HI and VLA data.  


## Discussion
For galaxies with diameters of <14' measured at a column density of 10^20^ atoms cm^-2^, the ALFALFA data and cleantools provides the closet match to resolution-matched VLA data.  In this size regime, the GALFA-HI data appear to not be as deeply deconvolved and show a larger fraction of the object's flux at larger radii.  This can be seen in UGC 4115 and UGC 5288 where the highest column density regions are systematically smaller than the ALFALFA/VLA data and the lower column density regions are systematically wider.  For galaxies larger than approximately 14', however, the GALFA-HI data appears to offer the best match to the spatial resolution-matched VLA data.  However, the GALFA-HI data still indicate that the deconvolution is not as thorough as it could be.  Peek & Heiles (2008) mention that secondary and lower-order coma lobes are not included in the deconvolution and 
this may be one reason discrepancies exist between GALFA-HI and VLA data.  

One possible explanation of the discrepancy between the ALFALFA observations and the modeled beams is that the beams maps used by cleantools are incomplete.  cleantools used the maps created as part of the A1963 project (Hoffman et at. 2006; Iwrin et al. 2008).  The maps for feeds 1 and 4, in particular, show truncations of the first coma lobes that were a result of insufficient declination coverage during the mapping procedure.  In contrast, the GALFA-HI data uses beam parametrizations for first coma lobe described in Heiles (2004).  In order to test the degree to which the truncated maps of feeds 1 and 4 affect the effective beam, the feed 1 and 4 
maps from the A1963 project where ``patched" using the GALFA parametrizations.  The rotation angle and scaling between the maps and the parametrizations were determined by examining the feed 0 coma ring in both data sets.  Once the scalings had been determined, they were applied to the feed 1 and 4 maps by replacing pixels in the maps that were more than 20% below the paramertized map.  Using these corrected maps, the effective beam pattern in the ALFALFA data was modeled again and no appreciable difference were found.  This indicates that if the lack of stripping of the modeled beam is the result of poor beam sampling, that it is restricted to secondary and lower-order coma lobes.

Another possible explanation to explain the difference in stripping between the ALFALFA and GALFA-HI data is that the stripes are suppressed in the GALFA-HI data by their use of a wider Gaussian sampling kernel.  Peek & Heiles (2008) list the FWHM of the GALFA-HI kernel to be 3', which is 50% larger than the standard 2' FWHM used by the ALFALFA survey.  To test this explanation, a custom ALFALFA data cube centered on Sextans B was built using the same sampling FWHM as the GALFA-HI data.  The increased width of the smoothing kernel does help to suppress the stripes and, in fact, completely removes the flux present on the outer-edge of the southern stripe.  The northern stripe remains, however, remains clear and continues to distort the isophots at less than ~2x10^19^ 
atoms cm^-2^.

## Links
 * [GALFA-HI Website](https://purcell.ssl.berkeley.edu/index.php)
 * [NRAO Data Value](http://archive.cv.nrao.edu/)
