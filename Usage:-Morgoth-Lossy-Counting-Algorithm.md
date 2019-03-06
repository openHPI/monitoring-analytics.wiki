## Lossy Counting Algorithm

The Lossy Counting Algorithm (LCA) counts the frequency of objects, in our case fingerprints. A fingerprint is created by a [fingerprinter](https://github.com/openHPI/monitoring-analytics/wiki/Usage:-Morgoth-Fingerprinter) and then evaluated by the LCA.   
The LCA has two different parameters `minimum Support` and `error tolerance`.   

The `minimum Support m` is a number between `0` and `1`and acts as a threshold for the rarity of a fingerprint. Every Fingerprint that has a higher frequency as the `minimum Support` value is considered frequent and every fingerprint with a frequency below the `minimum Support` value is considered rare. When configuring an alert, the variable `morgothMinSupport` corresponds to the `minimum Support`.

The LCA does not count every fingerprints frequency, but only the fingerprints which frequencies are above the `error tolerance e`. This saves space and memory and leads to some special [properties](http://docs.morgoth.io/docs/detection_framework/#lossy-counting) of the algorithm. Fingerprints that have a lower frequency than the `error tolerance` are dropped and their frequency wont be counted and stored anymore. This value must never be higher than the minimum support for the algorithm to work correctly. Again the variable `morgothErrorTolerance` inside the templates corresponds to this parameter.

It is recommended that `e` is significantly smaller than `m` because otherwise it could introduce false positives.
Lets say `e = m = 0.1` so every fingerprint with a frequence above 10% is normal and every fingerprint below is an anomaly. Now consider a fingerprint that has a true frequency of 11% so it is frequent and not an anomaly. Because of the variation in the occuring frequency, the counted value might drop below 10% for a short time but since `e` is 10% the counted frequency is dropped and an anomaly is signaled. Setting `e<m` will create a buffer which signaficantly reduces false positives.

## Detecting Anomalies

Whenever the LCA receives a fingerprint its frequency is checked. The result frequency is the `support`. If the `support` is smaller than the `minimum support` the event is considered rare and will be flagged as an anomaly.

## Anomaly Score

The anomaly score is a result of Morgoth and is emitted. The anomaly score is   
`1 - average(support)`. 
It says how frequent the emited anomaly was and might be helpful adjusting the alerts.
If, for example, the anomaly score was 0.95, it would mean that the emitted anomaly has been seen only 5% of the time.
The variable `morgothScoreField` is responsible for the field the anomaly score is written in.

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth">Usage: Morgoth ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth%20Fingerprinter">▶️ Usage: Morgoth Fingerpinter</a>