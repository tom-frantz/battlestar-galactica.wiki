# Stats    
This is a page that details all the stats and numbers present for everything in the game


## Categories of Stats    
This is where the main categories of stats will live, and their modifiers related to them.

### Piloting

### Combat

***

### Research and Development

### Engineering

### Logistics 

***

### Command Leadership

### Popularity


## Fleet Stats   

Stuff for the fleet.

*** 

## Ship Stats   
Stuff for the ship

*** 

## Subsystem stats   
`name`: The name of the subsystem.   
`hp`: The hitpoints for the subsystem.   
`stats`: The stats of each subsystem. Neatly organized below for your pleasure.   
`power`: How much power is required for the subsystem to work properly.
`crew_max`: How many crew members can use this at once.   
`crew_optimal`: How many crew members are needed to make this work at 100% efficiency.
`crew_current`: How many are currently working it. 

### Navigation   
`manoeuvre`: How limiting the pilot's cabin is in terms of manoeuvrability.   
`warp_timer`: How quickly warp courses can be plotted in this ship.   

### Propulsion   
`thrust_max`: The maximum amount of thrust to a ship.   
`thrust_current`: The current thrust of the ship.   
`fuel_consumption`: How much fuel is used by this ship.  
`manoeuvre`: The limiting of manoeuvre.    
`engines`: The amount of engines on board the ship.   

### Fuel Storage     
`fuel_max`: The max storage for fuel.   
`fuel_current`: The current fuel storage.   
`fuel_type`: The type of fuel that is being used.  

### Cabins     
`cabin_max`: The max amount of housing for this cabin.   
`cabin_current`: The amount of people housed currently.    
`cabin_quality`: The quality of the cabin. increases morale.   
`type`: What type of cabin it is, allowing for unique bonuses, i.e. `pilot's_cabin` would give pilots quicker response times.    
`cabins`: The total amount of cabins. Each inherit the properties above.    

### Power   
`power_max`: How much power can be produced by this sub system.   
`power_current`: How much power it is currently producing.   
`power_generators`: The total amount of generators. Each inherit the properties above.

### Life Support   
`life_support_max`: How much the life support can give per unit.    
`life_support_current`: How much they are currently producing
`life_support_generators`: How many generators there are. 

***

### Command
`planning`: The planning bonus towards operations, warp, and other factors.    
`organisation`: The organisation of those operations.   
`skill_boost`: A boost to character's skills situated in the command room, (and a lesser around the ship?)   

### Weapons   
`fire_rate`: How fast it fires.  
`damage_points`: How much damage it does.   
`guns`: The amount of guns the subsystem. Each inherit the damage and fire rate, and they can be individually destroyed, lowering the overall effectiveness.      

### Hanger    
`hanger_max`: The max amount the hanger can hold.   
`hanger_current`: The current amount taken.    

### Engineering Bay    
`max_facility`: The maximum level of which something can be done with the bay.   
`max_repair_speed`: The maximum speed something can be repaired.   
`max_construction_speed`: The maximum speed something can be constructed in.   

### Research
`max_facility`: Maximum level of research that can be completed.   
`speed`: How quickly the research can be completed.    

### Logistics
`speed`: How quickly supplies can be distributed effectively.    
`capacity`: How many supplies it can handle coming through it effectively per turn.   
`effectiveness`: How effective it is at doing it's job.

### Computer Lab
`speed`: How quickly something can be done.    

### Pilot's Briefing Room
`planning`:
`organisation`:
`skill_boost`:
`morale`:

### Launch Deck
`capacity`:   
`speed`:
`faultiness`:

### Prison
`capacity`:
`security`:

### Chapel
`size`:
`quality`:

### Recreation
`size`:
`quality`:

### Court
`size`:
`quality`:

### Cargo Hold
`cargo_max`:
`cargo_current`:
`current_storage`:

# General notes
Ship facilities only provide a cap, people provide the actual skill.    
i.e., if a person has a level 20 for engineering, but the engineering bay is only level 1, they won't be able to do much better than that. If a person has only a level 1, and is in a level 20 engineering bay, they will only be able to do what they can.    

Some facilities/stats will provide a constant bonus (Gun damage), but may vary in other aspects (Accuracy).