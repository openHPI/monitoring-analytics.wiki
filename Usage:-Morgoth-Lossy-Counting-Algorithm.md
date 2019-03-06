## Lossy Counting Algorithm

The Lossy Counting Algorithm (LCA) counts the frequency of objects, in our case fingerprints. A fingerprint is created by a [fingerprinter](https://github.com/openHPI/monitoring-analytics/wiki/Usage:-Morgoth-Fingerprinter) and then evaluated by the LCA.   
The LCA has two different parameters `minimum Support` and `error tolerance`.   

The `minimum Support` is a number between `0` and `1`and acts as a threshold for the rarity of a fingerprint. Every Fingerprint that has a higher frequency as the `minimum Support` value is considered frequent and every fingerprint with a frequency below the `minimum Support` value is considered rare. When configuring an alert, the variable `morgothSupport` corresponds to the `minimum Support`.

The `error tolerance` 

## Detecting Anomalies

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth">Usage: Morgoth ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth%20Fingerprinter">▶️ Usage: Morgoth Fingerpinter</a>