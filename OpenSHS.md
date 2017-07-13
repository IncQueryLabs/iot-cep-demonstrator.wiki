# OpenSHS
Open Smart Home Simulator

## Dependencies:
	* *python*
	* *blender*

## Start:
```
cd app/
python openshs start -c morning
```
Pressing *P*, will start the simulation. Some objects can be interacted by clicking on them.

## Interactable objects:

|    room    |    object    |         commands        |            chanel in            |            chanel out            |
|:----------:|:------------:|:-----------------------:|:-------------------------------:|:--------------------------------:|
|   kitchen  |              |                         |                                 |                                  |
|            |     door     | OPEN/CLOSED/LOCK/UNLOCK |                                 |                                  |
|            |     lamp     |          ON/OFF         |  out/kitchen_light_switch/state |  in/kitchen_light_switch/command |
|            |    fridge    |        OPEN/CLOSE       |      out/fridge_door/state      |      in/fridge_door/command      |
|            |     oven     |          ON/OFF         |          out/oven/state         |          in/oven/command         |
| livingroom |              |                         |                                 |                                  |
|            |      tv      |          ON/OFF         |         out/screen/state        |         in/screen/command        |
|            |     lamp     |          ON/OFF         |  out/living_light_switch/state  |  in/living_light_switch/command  |
|   bedroom  |              |                         |                                 |                                  |
|            |     door     | OPEN/CLOSED/LOCK/UNLOCK |                                 |                                  |
|            |     lamp     |          ON/OFF         |  out/bedroom_light_switch/state |  in/bedroom_light_switch/command |
|            | bedisde lamp |          ON/OFF         |       out/lamp_cover/state      |       in/lamp_cover/command      |
|            |   wardrobe   |       OPEN/CLOSED       |                                 |                                  |
|  bathroom  |              |                         |                                 |                                  |
|            |     door     | OPEN/CLOSED/LOCK/UNLOCK |                                 |                                  |
|            |     lamp     |          ON/OFF         | out/bathroom_light_switch/state | in/bathroom_light_switch/command |
|   hallway  |              |                         |                                 |                                  |
|            |  front door  | OPEN/CLOSED/LOCK/UNLOCK |                                 |                                  |
|            |     lamp     |          ON/OFF         |  out/hallway_light_switch/state |  in/hallway_light_switch/command |
|   office   |              |                         |                                 |                                  |
|            |     door     | OPEN/CLOSED/LOCK/UNLOCK |                                 |                                  |
|            |     lamp     |          ON/OFF         |  out/office_light_switch/state  |  in/office_light_switch/command  |
