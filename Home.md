## Irrigation Systems requirements
1. Full automated control of garden irrigation.
* Including weather station and watering sensors
* Excluding weather station and watering sensors
2. Full manual control of garden irrigation with disabled automatic mode. 
* Including weather station and watering sensors
* Excluding weather station and watering sensors
3. Ability to set ongoing rules for irrigation branches
4. Ability to temporary disabling of ongoing rules


## Phases
Phase 0:
* System can be de/activated from Arduino(in case of alarm)
* System can be de/activated from WEB(manual mode)
** Watering time is set to 5 minutes. To avoid over-irrigation 
** Add window with time of irigation
* Current branch's status is visible on UI for each branch

Phase 1:
* Add liquid control to water tank, so system can track time of irrigation

Phase 2:
* Add ability to create ongoing rules for watering
* Add controls for disabling automatic mode 

Phase 3:
* Add weather station, watering sensors to areas that are being irrigated