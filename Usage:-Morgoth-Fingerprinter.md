## General

Morgoth offers three different fingerprinters with individual calculations.
When more than one fingerprinter is used their results will be compared and based on the strategy a consensus is found.  
Therefore the variable `morgothConsensus` is used inside the templates. If the Value of this variable is between `0` and `1` a voting system will be used and if more than `morgothConsensus`-percent of the fingerprinters agree, a anomaly is thrown. The other possibility is to set the value to `-1` which leads to the use of an average `support` (more on that here[todo link to LCA Support stuff]) for determining the anomaly.
  
## Sigma Fingerprinter

This fingerprinter is designed for normal distributed values but might be sufficient for other distributions of data.
As a fingerprint the mean and the standard deviation is stored.  
If you want to use this parameter the variable `sigmaDeviation` must be set. Using this variable the LCA decides if this is an entire new fingerprint or if he already knows a similiar one. The higher the variable is, the more different are fingerprints allowed to be, to be recognized as the same. Followingly, the higher `sigmaDeviation` is set, the fewer anomalies are thrown.

## JSDIV Fingerprinter

The JSDIV fingerprinter implements the calculation of the [Jensen-Shannon Divergence](https://en.wikipedia.org/wiki/Jensen%E2%80%93Shannon_divergence).
Therefore it stores the histogram of the sample data and stores them as fingerprint. The difference between two fingerprints is calculated and if it is below a certain threshhold, they are assumed to be the same.    
JSDIV takes 4 parameters as an input `jsMin` and `jsMax`, being the minimum and maximum expected value of the incomming distribution as well as `jsBinWidth` and `jsPValue`. `jsBinWidth` is responsible for the number of elements which will be included in each column of the diagram. Altering this value might have significant impact on the number of anomalies. The variable `jsPValue` is used as confidence for comparing fingerprints. The Higher it is the more fingerprints are assumed to be the same and the fewer anomalies are thrown.

## KSTEST Fingerprinter  
The KSTEST implements the [Kolmogorov-Smirnov test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test), more specificaly the two-sample Kolmogorov–Smirnov test. As a Fingerprint the cummulative distribution function is used. The fingerprints are compared by computing the largest distance between two cummulative distribution functions and comparing it to a critical value.   
There are six commonly used levels for the critical threshold which are also present in Morgoth. 
The variable `ksConfidence` stores the chosen level, ranging from `0` to `5`. The higher the level is, the fewer anomalies are detected.

## And Which Fingerprinter Should I Use?
If we would knew a general and definite answer to this we could probably get some math prizes, but since we are ordinary IT students, we dont know. Unfortunately you have to try them and decide then, which works best for you. But we can offer you some hints from the developer of Morgoth [here](https://github.com/nathanielc/morgoth/issues/43).


---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage:%3A%20Morgoth%3A%20Lossy%3A%20Counting%3A%20Algorithm">Usage: Morgoth Lossy Counting Algorithm ◀️</a><a href="#">🎊 You've made it to the end!</a>