# Schematic Checklist: 
Project option:
* set inapplicable revision state to "no report'
* Open all Error Reporting and Connection Matrix during the early design

* Document Information(Part number, Engineer)
* Revision control Info
* BlockDiagram
* Common parts lib and alternative parts lib
* 
Naming Convention:
* ECU-SIGNAL-NAME-DOMAIN
* ECU-SIGNAL-NAME-L-DOMAIN
* ECU-SIGNAL-NAME-DOMAIN_N
* ECU-SIGNAL-NAME-DOMAIN_P


* Check all NetClass Label and Net Class Name (Label =!Net Class Name)
* BOM vs Non-BOM components (doesn't show in variant)
* Don't use 4 wire-node
* Schematic diff compare with the previous version
* Design notes required for each sub-circuits
* Sheet Symbol Parameter can set Net Class Name

Design:

Connector: EHS clearance, robust for cycle time, easy for manufacturing, sealed connector, stiff and not knock-off
Input ZSD protection: capacitor 0603 
CM voltage range and over-voltage range
Hotplug in overvoltage
TVS diode usually fails short and we should make sure TVS doesn't fail
FB, chokes required to reduce noise immission
 








