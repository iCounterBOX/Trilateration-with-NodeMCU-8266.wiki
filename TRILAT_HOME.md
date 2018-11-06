 # What is the GOAL?

The GOAL of this "thing" is to answer the simple Question: 

**Would it be possible to prcisely detect a mobile Device over its RSSI signal via TRILATERATION?**

A specific Chapter will step through the "material" i found in the WEB. ( youtube, blog´s, etc )

**The very rough basic concept is as follows**

We construct 3 Double-Nodes...one of those nodes is the sniffer ( for mac, rssi and stuff ) sending the collected results via PJON to its Partner MCU of the Double-Node ( Sender )...each of the 3 Double-Node-Senders transfer those Data to a webservice e.g. DB..Synch is done via UDP...so one of the D-Nodes has a Master-Role. On database side i made some specific "filtering" based on THE [KALMAN FILTER](https://de.wikipedia.org/wiki/Kalman-Filter)...now die RSSI is ready and giving coordinates...the moment this is looking very promising...but just to "see" this in DB or with report builder is for sure not enought...next days i will bring this into a webGL ( ThreeJS ) "Engine" and then  hopefully will see my Trilateral POINT visualized in Real-Time....

This doc here will be build in parallel to the development of all this...it´s now 6.11.2018 ...12:40