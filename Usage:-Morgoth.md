Morgoth is a anomaly detection framework for kapacitor written in go. You can check the [Github page](https://github.com/nathanielc/morgoth) or the [documentation](http://docs.morgoth.io/docs/) for more details. Details about the implementation can be found [here](https://godoc.org/github.com/nathanielc/morgoth).


Kapacitor itself has the possibility to send alerts but simple thresholds or calculations are often insufficient in detecting anomalies. 

That is why we are using Morgoth to detect anomalies and unusual behavior in data streams which include some kind of patterns. You could imagine a developement system which runs all tests once a day. These tests could fill the entire memory and thus would lead to an alert if you did simple threshold checking. Using Morgoth you would not get an alert since he knows this pattern and knows that it is frequent and thus not an anomaly.
The second advantage of Morgoth is, that you do not need to know any concrete threshhold values. It is not necessary to check the system for, lets say, the highest 'normal' memory usage of your system or each concrete server, since Morgoths anomaly detection is based on the values he has seen so far.


---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Create%20Alerts">Usage: Create Alerts ◀️</a><a href="#">🎊 You've made it to the end!</a>
</div>