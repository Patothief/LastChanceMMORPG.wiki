Welcome to the LastChanceMMORPG wiki!

player creation:
- name
- sex
- color
- characteristics (point based)
	- height
	- weight
	- education

TABLES:
-----------------------------------------

player:
- name
- sex
- color
- height
- weight
- education
- max_health (weight)
- max_actions (education)
- max_inventory (height)
- health 
- actions 
- inventory 
	- resources
- rocket_role (0 - not assigned, 1 - participant, 2 - engineer, 3 - pilot, 4 - commander)
	
rocket_role:


resources:
- fuel
- food (heals)
- metal
- weapons

rocket roles:
- lvl 4: one who build rocket site, all permisions
- lvl 3: all except disband, launch and land
- lvl 2: lvl 2 except promote, demote, kick, unload
- lvl 1: lvl 3 except accept

- lvl 1: build, load
- lvl 2: + accept
- lvl 3: + promote, demote, kick, unload
- lvl 4: + launch, land, disband


pages:
- shelter
	- show story
	- show hall of fame (rockets successfully landed; with crew)
	- show/manage inventory, drop items
	- button to go to search page
	- button to go to rocket page
- search
	- show health
	- show actions remaining
	- search
		- can find resources or AI enemy
		- fight enemy or flee
			- fight uses weapons can lower hp but gives loot (weapons)
			- death penalty?
	- eat food (heals)
	- button to go to rockets page
	- button to go to shelter page
	
- rocket
	- show status (no rocket, building, loading)
	- if not joined: allow to create new site for 100 metal (name rocket) and list all other sites allowing join request
	- if joined: 
		- allow to build (1000 metals to build), max inventory, max crew
		- load and show all members with roles (can load only when built)
		- show "launch" button (can launch only when fueled) (role dependant)
			- can launch with threshold fuel, but excess fuel is used for further travel
		- members management, accept, propote, demote, kick (role dependant)
		- disband site (role dependant)
		- show chat (with log (log is full line), who did what)
		
	- button to go to search page
	- button to go to shelter page

when is space:
-----------------------------------------
pages:
- bridge
	- fuel remaining
	- scan (mostly finds nothing)
		- can find new planets (small chance)
			- if land, game successfull end -> hall of fame
		- can find resources
		- can find enemy
	- show chat (with log)
- cargo
	- jettison cargo
	- eat food (heals)