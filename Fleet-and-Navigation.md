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

***

- Ships can have different compartments, each with their own health and other attributes.
- Ships can be modified to make different compartments, or retrofit them for other purposes
- Ships can be damaged and repaired
- Ships can move between fleets
- 

## Code Structures #
Code Structures for classes and definitions

### FleetHandler #
`fleets`: A list of `Fleet` Objects  

***

### Fleet #
`ships`: A list of `Ship` objects.  

***

### Ship #
`ID`: The ID of the ship. The BattleStar will take 0, vipers take the next set, then raptors, and so on. i.e., `0`  
`name`: The Name of the ship, i.e., `Colonial One`  
`structure`: A list of the layers of hull and armor, which then each have their own max health and current health. i.e., `[['1000', '500'], ['100', '90']]`  
`modules`: A list of module objects.

*** 

### Modules #
`Name`: The the name of the module 