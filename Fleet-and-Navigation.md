# Fleet and Navigation #
## Features #
- The player can create, manage, and delete fleets
- The player can send fleets to different destinations/conduct certain missions
- Fleets can range from single raptor squads or all the way to the combined forces of the human race.
- Fleets can engage in combat with Cylons.
- Assign missions to fleets that leave the BSG 
  - Rendezvous 
  - Strike missions
  - Scouting
- Use radios to communicate. If a fleet leaves radio contact/visual contact, they will blink out of existence till they resurface.    
- Fleets can move around a Solar System, to other bodies in the system

***

- Ships can have different compartments, each with their own health and other attributes.
- Ships can be modified to make different compartments, or retrofit them for other purposes
- Ships can be damaged and repaired
- Ships can move between fleets

## Code Structures #
Code Structures for classes and definitions

### FleetHandler (object) #
`fleets`: A list of `Fleet` Objects  

This will also soon contain all the methods, such as `apply_damage()` or `increase_fire_rate()` that can be applied to ships, or an entire fleet.  

***

### Fleet (object) #
`ships`: A list of `Ship` objects.  
`acceleration`: The acceleration of the slowest ship. Saved here for simplicity sake.     
`location`: The location of the fleet. The type of location, i.e. `orbit`, and the position itself, i.e. `Caprica` should be saved     

***

### Ship (object) #
`ID`: The ID of the ship. The BattleStar will take 0, vipers take the next set, then raptors, and so on. i.e., `0`.  
`name`: The Name of the ship, i.e., `'Colonial One'`. 
`crew`: The crew number for the ship. 
`structure`: A list of the layers of hull and armor, which then each have their own max health and current health. i.e., `{'armor': [1000, 500], 'hull': [100, 90]}`.   
`subsystems`: A list of subsystem objects.  
`mass`: mass of the ship  
`acceleration`: The speed of the ship. Defined from engine subsystem and mass of the ship  


*** 

### Subsystems (object) #
`name`: The the name of the subsystem.    
`hp`: The max and current HP for subsystem.   
`stats`: The stats and bonuses the subsystem provides to the ship.

***

### Subsystem Types    
These are all the names of subsystems, and stats are assigned to them. Ones above the HR are compulsory for every ship unless stated otherwise, and below are extras for special bonuses.      
`navigation`:  Where the ship is piloted from. Can also double as a `command` module.  
`propulsion`: Every ship needs engines.  
`fuel_storage`: Fuel for `propulsion` module  
`cabin`: Somewhere for crew. Not needed if drone.  
`power`: Something to generate power for computers/navigation. Other modules can require power.  
`life_support`: The support for the crew. For vipers, this comes in the form of their space suits.  

***

`command`: The Command hub for ships.    
`weapons`: The weapons systems for the ship.  
`hanger`: The docking bay for vipers/raptors and other smaller ships.  
`engineering_bay`: Allows for engineering projects to be completed.  
`research`: Allows for research and development of special projects among the fleet.     
`logistics`: Improves logistics and management throughout the fleet.   
`computing`: Works in a similar fashion to logistics, can also be used for other purposes.   
`pilot's_briefing_room`: Where pilots can be briefed for their missions.   
`launch_deck`: Allows for the use of launch pods for rapid deployment.  
`prison`: Allows for the capture and storage of prisioners.   
`chapel`: Allows for a dedicated space for religious purposes.     
`recreational`: Allows for a rec space.    
`court`: A dedicated justice department can effect the population's happiness/morale/contention.    
`cargo_bay`: A dedicated spot for storing large cargo.      

