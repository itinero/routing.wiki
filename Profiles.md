## Concepts

To configure routing in Itinero there are three main concepts, Vehicles, Profiles and Profile instances:

- Vehicle: A **definition of a vehicle** that travels the network. This can be a _car_ but also a _pedestrian_ for example.
- Profile: A profile describes **the behaviour of a vehicle**. For a car this could be _shortest_ or _fastest_ taking the shortest or fastest route respectively. For bicycles this could be _recreational_ meaning this profile focuses on nice routes to get from A to B.
- Profile instances: A profile instance is a **profile with constraints** for example a configurable weight and height of a vehicle.

## Lua

A vehicle can be defined by a lua script. This vehicle definition get embedded in a routerdb when created. 

```lua
name = "car"


-- whitelists for profile and meta
profile_whitelist = {
	"highway"
}
meta_whitelist = {
	"name"
}

-- profile definitions linking a function to a profile
profiles = {
	{
		name = "",
		function_name = "factor_and_speed",
		metric = "time"
	},
	{ 
		name = "shortest",
		function_name = "factor_and_speed",
		metric = "distance",
	}
}

-- the main function turning attributes into a factor_and_speed and a tag whitelist
function factor_and_speed (attributes, result)

	 result.speed = 0
	 result.direction = 0
	 result.canstop = true
	 result.attributes_to_keep = {}

	 -- get default speed profiles
	 local highway = attributes.highway
	 if highway == "motorway" or 
	    highway == "motorway_link" then
		result.speed = 100 -- speed in km/h
		result.direction = 0
		result.canstop = true
		result.attributes_to_keep.highway = highway
	end
end
```