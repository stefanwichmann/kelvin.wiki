Right now Kelvin only knows a room and will handle all your devices in one schedule. If you want to handle multiple rooms differently (different light associations, different timings and settings) you can do this by running multiple instances of Kelvin with separate configurations.

# Scenario
To help you get started imagine the following scenario:
- You have three rooms: `livingroom`, `bedroom` and `kitchen`
- Each room has one light: `Light 1 in the livingroom`, `Light 2 in the bedroom` and `Light 3 in the kitchen`

# Setup
Open a terminal and navigate to your Kelvin folder. Start Kelvin (`./kelvin`) to generate a default configuration and to authenticate at your bridge. Once it found all your lights kill it by pressing `Ctrl+c`. Now create the following folder structure:
```
mkdir livingroom
mkdir bedroom
mkdir kitchen
cp config.json livingroom
cp config.json bedroom
mv config.json kitchen
```
Now edit `livingroom/config.json` and exclude the lights 2 and 3. In `bedroom/config.json` exclude lights 1 and 3. In `kitchen/config.json` exclude lights 2 and 3. In addition to this adjust every configuration to your schedule and needs.

# Run
In your terminal navigate to the Kelvin folder again. Now you can run three instances of Kelvin with the different configurations:
```
cd livingroom
../kelvin &> ../livingroom.log &
cd ../bedroom
../kelvin &> ../bedroom.log &
cd ../kitchen
../kelvin &> ../kitchen.log &
cd ..
```

The whole process is pretty fail safe but there are two common sources of errors:

- Don't forget to setup your bridge before cloning the configurations. Otherwise the discovery process will mess things up.
- Make sure you get the exclusions right. Otherwise Kelvin will switch to manual mode because multiple processes change the light states.