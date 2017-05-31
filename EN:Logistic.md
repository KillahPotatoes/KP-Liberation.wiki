The Logistic System in Liberation provides you a possibility to gather resources from your production sectors without needing to transport them by yourself. So this system is a suitable replacement of the old "passive income" option for smaller groups of players.

To access the dialog, you need to have at least 2 legit destinations for the logistic system (FOBs, cities and factories). Also only the commander can access the dialog and he has to be at a FOB.

## The Logistic Overview Dialog
![Liberation Logistic Overview](https://www.killahpotatoes.de/images/arma/liblogieng.png)

### Area 1
Overview for the Logistic Groups. The areas 2, 3 and 4 will only be shown if you've at least one logistic group added.

#### 1 - Add
Create a new group

#### 2 - Del
Delete a group. This can only be done if the group has no mission and no truck assigned.

### Area 2
Logistic group status information.

#### 1 - Status
Indicates the current status of the logistic group:
* Standby: In this status the group is ready to receive a new mission or get trucks assigned/unassigned.
* Loading: The group has reached one of the destinations and starts loading the resources. It takes 1 minute for each truck to load 3 resource crates plus another minute to get ready for proceeding.
* Travel: The travel status is shown, when the group will drive from one destination to the other one.
* Abort: The current mission is aborted. The group will drive back to the last destination they're coming from, unload possible loaded resources and prepare themself for the next mission.

#### 2 - Time left
The time which is left until the actual status is done and the next status will be reached. **The timer display isn't updating when you've opened the dialog. You've to close and reopen, to update the timer display.** And there are also two special indicators:
* No resources: If you see this, it means that the logistic group is currently at a destination and can't find enough resources to load up the group. But basicly it's nothing to worry about, as the group is waiting there and will check every minute of there are now enough resources. If you are producing supplies and the group shall transport supplies from this sector, then you can just leave it. As soon as the sector produced enough supplies, they will be loaded up and the convoy will continue.
* No storagespace: Basicly the same as above. If there is not enough storage space at a destination where something should be unloaded, then the convoy will wait there with this message. Be sure to either build an additional storage area or unload some crates from the actual one. The convoy will check for the storage space every minute.

#### 3 - Next Destination
Shows A or B to indicate which will be the next destination the convoy arrives.
* Showing A when: Is at B and loads/unloads there, is traveling to A or aborting to A.
* Showing B when: Is at A and loads/unloads there, is traveling to B or aborting to B.

### Area 3
Information about the amount of trucks and currently loaded resources.

#### 1 - Assigned Trucks
Displays the amount of trucks which are assigned to this logistic group.

#### 2, 3 & 4 - Amounts of currently loaded resources.
Shows the amount of resources (not crate count) of the resources which are currently loaded on the trucks of the convoy.

#### 5 - Assign Truck
Assign a truck to the logistic group. This is only possible if the group is in the standby status and you need 100 supplies and 100 fuel in your local storage area to assign one.

#### 6 - Unassign Truck
This button let you unassign a truck from the logistic group. Also only possible if the group is in the standby status. You will receive 50 supplies and 50 fuel from unassigning a truck.

### Area 4
Mission planning area.

#### 1 & 2 - Destination A and B
With this both dropdown menus you can choose which destination of your FOBs and production sectors should be the missions destination A and B.

#### 3 & 4 - Total amount of resources to gather from each destination
The boxes under the dropdowns are for entering the amount of resources. From left to right: Supplies, Ammo, Fuel. This are amounts and not crate counts. The entered amount is for the whole mission, so it can surely exceed the capacity of your trucks in the group (3 crates per truck with a max of 100 per crate).

#### 5 - Confirm Mission
With this button you can assign the mission to your group which you've planned above. The mission won't be accepted if:
* Not both destinations are set.
* Same sector for destination A and B selected.
* Same resource set for transport from A to B and B to A.
* No resources set for transport.
* There is already any kind of route established between the selected destinations.

#### 6 - Abort Mission
If the group is currently assigned to a mission you can use this button to abort the mission. The group will turn around and drive back to the last destination, unload the possible loaded resources and prepares for the next assignment.

## Creating a "passive income"
To use the logistic system as a replacement for the passive income, you should do what I'll explain in the following example:

Let's assume you've a FOB and a factory sector where you produce ammo:
* Create a logistic group with one truck.
* Select the factory sector as destination A.
* In the field of destination A for ammo enter something like 100000.
* As destination B you select the FOB.
* Confirm the mission.

This will result in the following behaviour:
* The group will start at destination A and waits there until 300 ammo is produced.
* If the 300 ammo is available at the sector storage it will be loaded on the truck.
* The group drives to your FOB and unload the 300 ammo there.
* Afterwards it will drive back to the factory sector and waits again until 300 ammo is available.
* So the truck will drive back and forth the whole time (as it will take some time to gather 100000 resources).
* With this setting you'll produce a automatic passive income of 300 ammo every 1,5 hours per sector (with resource multiplier 1)

If you change sometimes the production in a sector, you can also set for this example the resources for destination A to 100000 supplies, 100000 ammo and 100000 fuel. This will result in the behaviour that the truck will carry whatever you produce at the sector and bring it to the FOB you choosed.