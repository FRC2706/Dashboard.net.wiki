Welcome to the Dashboard.net wiki!
Here we'll outline a couple of the important things for interfacing with the Dashboard from NetworkTables.

# Displaying Warnings from the robot
The dashboard allows for the display of multiple warnings simultaneously. This feature is accessible from the robot too, using Networktables. To add a warning, simply put the desired warning text as a string to the key `SmartDashboard/Warnings/AddQueue`. To remove that same warning, put the same text to `SmartDashboard/Warnings/RemoveQueue`. 

The warnings being currently displayed on the dashboard are available as a string array on NetworkTables under the key `SmartDashboard/Warnings/CurrentWarnings`. This is a read only list. If it is edited externally, the dashboard detects the change and re-puts the current warnings to NetworkTables.

# Autonomous selection
Autonomous selection comprises three stages: Side selection, sending modes and mode selection.

## Side selection
The user selects the starting side of the robot - one of left, right or center. The selected side is then put to Networktables under the location `SmartDashboard/autonomous/selected_position` as a single character string, "l", "c" or "r"/

## Sending modes
This stage is where the robot sends the available modes for the selected side to the dashboard.

Put a Json encoded dictionary with the autonomous modes and their keys to the Networktables path `SmartDashboard/autonomous/auto_modes`. The key portion of the dictionary is the internal key that is used to recognize the unique mode. The value is the label that is displayed on the dashboard.

## Mode selection
This stage is where the drivers select which mode they intend to use. The Dashboard puts the key of the top three selected modes (if there are less than three modes, it will put what it can) to Networktables as a Json encoded string array list of the autonomous mode keys provided by the robot. The key under which they are sent is "SmartDashboard/autonomous/selected_modes"

Note that the modes are sent to the robot as soon as they are received, so that if the drivers do not change the order of the modes from what is sent, there will be selected modes available.

## Example autonomous selection procedure
1. Drivers select right side start --> "r" is put to Networktables at key `SmartDashboard/autonomous/selected_position`
2. Robot receives selected sides and sends Json encodes dictionary for that side --> {"m1" : "mode 1", "m2" : "mode 2", "m3", "mode 3"} is put to `SmartDashboard/autonomous/auto_modes`
3. Dashboard receives autonomous modes and displays them to the user. Sends the top three prioritized modes immediately to the key `SmartDashboard/autonomous/selected_modes`
4. If the user changes the order of the modes, they are sent again.

# Logging
The dashboard is able to record the robot logs being sent onto Networktables.

In order to save logs, the option needs to be enabled in the dashboard (option is in bottom left of dashboard).

Logs from the robot are sent to networktables under `logging-level/Value`. Then, once the boolean at `logging-level/save` is set to true, the logs are saved and `logging-level/Value` and `logging-level/save` are reset to an empty byte array and false respectively. 

Once the logs have been saved, they can be viewed by entering the dashboard, opening up the overflow and pressing "Explore Logs"