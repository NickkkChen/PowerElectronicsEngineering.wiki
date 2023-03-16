# Schematic Checklist: 
Project option:
* set inapplicable revision state to "no report'
* Open all Error Reporting and Connection Matrix during the early design

* Check item number at bottom of each schematic sheet for correct PN Document Information(Part number, Engineer)
* Revision control Info
* BlockDiagram
* Common parts lib and alternative parts lib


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

# Design Checklist:

* Connector: EHS clearance, robust for cycle time, easy for manufacturing, sealed connector, stiff and not knock-off
* Input ZSD protection: capacitor 0603 
* CM voltage range and over-voltage range
* Hot-plug in overvoltage
* TVS diode usually fails short and we should make sure TVS doesn't fail
* FB, chokes required to reduce noise emission
* Ycap at all terminals
* AUX power supply current rating note
* Low power consumption note


# Layout Checklist:

Check revision number to match PCB
Download latest vault components; Make sure all parts are in vault before release
Check clearances and creepage and check order (inner/outer)
repour venting/thieving

Have some space at edge for signal routing; good place to route without high power trace

* signal boundary 
* signal shielding layer


* Testing pad no solder/paste layer
* remove unused pads

* Ycap put close to AC, DC terminals
* PCB stack up: copper thickness, insulation material, voltage insulation
* thicker copper, bigger pitch of trace and size of drills
* Trace width calculator (cooling factor, frequency, copper oz, length)
* Screw/through-hole clearance
* High profile component edge clearance
* Testing pad clearance
* Capacitor/inductor clearance
* big resistor crack due to PCB bending



DRC Cleanup:
* Breakdown DRC into different categories: ICT, shorting nets, clearance violation, PCB DFM constraint, Fabrication testing pad, un-routed net
* Breakdown DRC into different sections of PCB
* Breakdown DRC resolve time for different issue, violation clearance gap distribution
![image](https://user-images.githubusercontent.com/125828961/224456881-c6974cd9-6f42-41f5-92f7-5f47de07cbf0.png)
* Net class review

Priority:
1. functionality
2. manufacturing
3. cost reduction


Gate driver design:
* starting with higher gate resistance













