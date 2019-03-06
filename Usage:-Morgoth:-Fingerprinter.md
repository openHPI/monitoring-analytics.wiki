## General

Morgoth offers three different fingerprinters with individual calculations.
When more than one fingerprinter is used their results will be compared and based on the strategy a consensus is found.  
Therefore the variable _morgothConsensus_ is used inside the templates. If the Value of this variable is between `0` and `1` a voting system will be used and if more than _morgothConsensus_ percent of the fingerprinters agree, a anomaly is thrown. The other possibility is to set the value to `-1` which leads to the use of an average _Support_ (more on that here[todo link to LCA Support stuff]) for determining the anomaly 
  
## Sigma Fingerprinter



---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth">Usage: Morgoth ◀️</a><a href="#">🎊 You've made it to the end!</a>