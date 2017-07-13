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

|    room    | object | commands |     chanel in    |     chanel out    |
|:----------:|:------:|:--------:|:----------------:|:-----------------:|
| livingroom |        |          |                  |                   |
|            |   tv   |          | out/screen/state | in/screen/command |
|            |        |    ON    |                  |                   |
|            |        |    OFF   |                  |                   |

. kitchen
* door
** open
** close
** lock
** unlock
* lamp
** on
** off
* fridge
** open
** close
* oven
** on
** off

. bedroom
* door
** open
** close
** lock
** unlock
* lamp
** on
** off
* bedside lamp
** on
** off
* wardrobe
** open
** close

. bathroom
* door
** open
** close
** lock
** unlock
* lamp
** on
** off

. corridor
* front door
** open
** close
** lock
** unlock
* lamp
** on
** off

. livingroom
* lamp
** on
** off

. workroom
* door
** open
** close
** lock
** unlock
* lamp
** on
** off
