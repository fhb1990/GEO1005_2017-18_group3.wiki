At some time during the day, the Police Headquarters receive information on a terrorist attack in the city of Rotterdam. After confirming the incident, it is decided that evacuation of the area is necessary. The main goal of our application is to provide the user with different routes from a given target needed to be evacuated to a safe location.

The application starts and three different types of information are depicted in the very first screen:
- **Buildings** inside the municipality of Rotterdam
- The **road network**

Then the first set of inputs is set:
- **Time** of the attack
- **Location** of the attack
- **Buffer size**, the area around the location of the attack which needs to be evacuated. The size depends on the specific type of the attack (bomb attack, gas attack etc.)

The above inputs are processed and the program leads the user to the second interface which shows:

****Buildings of High Priority****
These are buildings that need to be prioritized during the evacuation process. The program focus on three kinds of such buildings:_ Hospitals, Schools and Nursery Houses_.

After having determined this information, the Headquarters must assign different police departments to each of the buildings of high priority inside the buffer zone. To do that, the application leads to the third interface where a specific building (Target) is picked and for that we get the following information:
	
**1. Population to be Evacuated**
Based on census data and the buildings of high priority that lie inside the buffer zone, the number of people to be evacuated is estimated.

**2. Places Available for Evacuation**
These are places outside the buffer zone that are available to be used as evacuation concentration points. For example, for a hospital inside the buffer zone this could be another hospital closest to the boundary of the buffer zone. We consider hospitals, schools, gymnasiums, sport fields and their capability.

**3. List of Routes from Target to Safe Locations**
The program provides the user with a list of routes that lead from the target building to different safe locations nearby. The routes are listed in descending order according to different criteria (for example, estimated travel time and capacity).

The user picks the location and route that satisfy all needs for the current situation. After that, the program leads the user again to the interface with all buildings of high priority. The building that has been studied is marked and the user is able to pick yet another target to examine. This process iterates till all buildings are served.



