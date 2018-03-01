# Chrysler Pacifica 2017 Hybrid

To look up technical details (pin-outs) on electronic parts, search this site: http://connectors.dcctools.com/home.htm

For example, here's the connector for the forward-facing camera (68251812AG) that's next to the rear-view mirror: http://connectors.dcctools.com/details.htm?id=203000

Here are my guesses for the CAN signals: https://github.com/adhintz/opendbc/wiki/Chrysler-Pacifica-2017-Hybrid-DBC-guesses

CAN buses mentioned with examples:
* IHS  
  * sensor blind spot  http://connectors.dcctools.com/details.htm?id=202861  
  * MODULE-VIDEO ROUTING C1 http://connectors.dcctools.com/details.htm?id=203054
  * MODULE-CENTRAL VISION PROCESSING C1 http://connectors.dcctools.com/details.htm?id=203059
* CAN C  ( also CAN C PRIVATE FUSION BUS )
  * forward-facing camera http://connectors.dcctools.com/details.htm?id=203000
  * MODULE-PARK ASSIST C1 http://connectors.dcctools.com/details.htm?id=203204

List of CAN buses based on part list: CAN C BODY, CAN C IP, CAN IHS BODY, CAN IHS IP.
IHS is interior high speed (less critical systems). C is for more critical systems.