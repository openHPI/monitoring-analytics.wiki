## General

Morgoth offers three different fingerprinters with individual calculations.
When more than one fingerprinter is used their results will be compared and based on the strategy a consensus is found.  
Therefore the variable `morgothConsensus` is used inside the templates. If the Value of this variable is between `0` and `1` a voting system will be used and if more than `morgothConsensus`-percent of the fingerprinters agree, a anomaly is thrown. The other possibility is to set the value to `-1` which leads to the use of an average `support` (more on that here[todo link to LCA Support stuff]) for determining the anomaly.
  
## Sigma Fingerprinter

This fingerprinter is designed for normal distributed values but might be sufficient for other distributions of data.
As a fingerprint the mean and the standard deviation is stored.  
If you want to use this parameter the variable `sigmaDeviation` must be set. Using this variable the LCA decides if this is an entire new fingerprint or if he already knows a similiar one. The higher the variable is, the more different are fingerprints allowed to be, to be recognized as the same. Followingly, the higher `sigmaDeviation` is set, the fewer anomalies are thrown.

## JSDIV Fingerprinter

The JSDIV Fingerprinter implements the calculation of the [Jensen-Shannon Divergence](https://en.wikipedia.org/wiki/Jensen%E2%80%93Shannon_divergence).


---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth">Usage: Morgoth ◀️</a><a href="#">🎊 You've made it to the end!</a>