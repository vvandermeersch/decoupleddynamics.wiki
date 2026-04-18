# Methods found in the literature for estimating GSL from fluxes
| Source  | Variable | Method | Threshold | Notes |
| ------------- | ------------- | ------------ | ------------ | ------------ |
| [Influence of spring and autumn phenological transitions on forest ecosystem productivity](https://royalsocietypublishing.org/rstb/article-abstract/365/1555/3227/21397/Influence-of-spring-and-autumn-phenological?redirectedFrom=fulltext)| NEP, GEP (where NEP = GEP - ER) | Smoothing Splines | 1) Source-Sink: NEP = 0<br>2) NEP Threshold: 1 g C m-2 d-1<br>3) GEP Absolute: 2, 4, and 6 g C m-2 d-1<br>4) GEP Relative: 25, 50, 75% of peak daily GEP | Relative GEP threshold used due to variation in peak GEP between sites|
|[Spring initiation and autumn cessation of boreal coniferous forest CO2 exchange assessed by meteorological and biological variables](https://b.tellusjournals.se/articles/10.1111/j.1600-0889.2009.00441.x)| NEE |5-Day Moving Average|Start and end marked by limit when NEE exceeds the 10th percentile of all daily maximum uptake values from June and July by 20%|Threshold of 20% chosen because 13-22% range produced similar results to temperature index|
|[Interannual variability of net ecosystem productivity in forests is explained by carbon flux phenology in autumn](https://www.jstor.org/stable/42568526?searchText=&searchUri=&ab_segments=&searchKey=&refreqid=fastly-default%3Ab00564115d37480c66da32ddb38c200e&initiator=recommender&seq=3)|GPP|Negative exponential model, using polynomial regression and weights computed from the Gaussian density function|10% of annual maximum smoothed daily GPP|Threshold GPP in the range of 0.5-1.5 g С m-2 day-1 accounts for both interannual and spatial variations|
|[No trends in spring and autumn phenology during the global warming hiatus](https://www.nature.com/articles/s41467-019-10235-8)|GPP|Moving average filter (weights calculated from Gaussian density function)|15% of multi-year max daily GPP|Variation in threshold between ecosystems: 1 to 2 g C m-2 day-1|
|[Reevaluating growing season length controls on net ecosystem production in evergreen conifer forests](https://www.nature.com/articles/s41598-018-36065-0)|NEP|1) Variable Length Regression (VLR)<br>2) 5-day (LST) or 10-day (HST) moving average<br>3) Carbon Uptake Period (CUP)|1) VLR: Start and end date represented by days of steepest / shallowest NEP slope<br>2) Moving Average: NEP = 0<br>3) CUP: # of days with NEP > 0|VLR had lowest interannual within-site GSL variability, CUP had highest<br><br>Average variation of 21 days in GSL estimation between 5 and 10 day moving average windows|
[Monitoring agroecosystem productivity and phenology at a national scale: A metric assessment framework](https://www.sciencedirect.com/science/article/pii/S1470160X21008128?via%3Dihub)|GPP|LOESS|50% of maximum GPP|Correspondence was similar for a 25% threshold but much lower for 10%|
[Climate controls over the net carbon uptake period and amplitude of net ecosystem production in temperate and boreal ecosystems](https://www.sciencedirect.com/science/article/pii/S0168192317301685?via%3Dihub)|NEP|10-Day Moving Average|NEP = 0|This paper points out that GSL tends to be longer than CUP (which is affected by balance between ecosystem respiration and photosynthesis)|
|[A long-term record of carbon exchange in a boreal black spruce forest: means, responses to interannual variability, and decadal trends](https://onlinelibrary.wiley.com/doi/10.1111/j.1365-2486.2006.01221.x)|GEE found as NEE - R, where R is calculated ecosystem respiration|5-Day Moving Average|10% of summertime maximum GEE|Did not define GSL only based on sign since NEE turns positive in July and August due to high respiration rates|











