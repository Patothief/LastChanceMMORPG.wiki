# Welcome to the LastChanceMMORPG wiki!

Small rogue-like text-based team-based browser MMORPG.
This is a two-man hobby project (me and my 10yo son).

Huge asteroid is approaching Earth and players need to unite and build a rocket, fuel it, load it with cargo and launch into space. Players have 10 real-time days to do so and everyone and everything still on Earth after that time will be destroyed.

Players who did manage to launch into space have a maximum of 7 real-time days to find a habitable planet and land on it. Those who succeed will be remembered in the Hall of fame. Eventually all rockets will run out of fuel and game will end, leaving some unfortunate souls to float in space forever.

Players will be able to build rocket launch pad, build rocket (different types), load it with cargo and team up with other players. Once ready, they can launch into space and search for new home.


# Details

## Game flow

Game is initially in state "ended":
- short period after the game end and before start (2 days)
- also initial state of the game
- registration is not possible, unregistered players can only see start date
- registered players can log in and see game results (all rockets with members)
- start/wipe date is set in db
- event is set in db to start date when:
    - tables "player", "rocket" and "chat" are wiped
    - game state is updated to next event (start/wipe)

Pre-apocalypse (start/wipe):
- 10 days before the asteroid hit
- everyone can see asteroid hit date
- registrations are open
- asteroid hit date is set in db
- players can act on Earth or launch rocket and continue in space
- event is set in db to asteroid hit date when:
    - game state is updated to next event (asteroid hit)

Post-apocalypse (asteroid hit):
- there is no Earth any more
- players who did not manage to escape are dead and rockets destroyed
- 7 days before everyone runs out of fuel
- end date is set in db
- everyone can see end date
- players who register now can only play some secondary roles like attacking other players rockets or so
- rockets who land on planet, end up in hall of fame (news section)
- event is set in db to asteroid hit date when:
    - game state is updated to next event (end game)


## Player creation
- name
- sex
- color
- characteristics (point based)
	- height
	- weight
	- education

## Resources
- fuel
- food (heals)
- metal
- weapons

## Rocket roles

- lvl 4: one who build rocket site, all permisions
- lvl 3: all except disband, launch and land
- lvl 2: lvl 2 except promote, demote, kick, unload
- lvl 1: lvl 3 except accept

***

- lvl 1: build, load
- lvl 2: + accept
- lvl 3: + promote, demote, kick, unload
- lvl 4: + launch, land, disband

# Tables

game_state:
- state: pre-apocalypse, post-apocalypse, ended
- next_date (reset, asteroid hit, end)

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
- rocket_id
- rocket_role (0 - not assigned, 1 - participant, 2 - engineer, 3 - pilot, 4 - commander)

rocket_type:
- id
- name
- metals_required
- max_fuel
- max_crew
- max_cargo
- launch_fuel

rocket:
- id
- name
- rocket_type_id
- fuel
- food
- weapons
- state: 0 - building, 1 - loading, 2 - launched, 3 - landed

chat:
- id
- rocket_id
- player
- message

news:
- id
- description (e.g.: "Rocket Kviki landed on planet Holulu with WishFish, Robi and Juli")
- date

# UI pages

## While on Earth

### Shelter
	- show story
	- show news (rockets successfully landed, with crew; other news possible)
	- show/manage inventory, drop items
        - global chat
	- button to go to wilderness page
	- button to go to rocket page
### Wilderness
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
	
### Rocket
	- show status (no rocket, building, loading)
	- if not joined: allow to create new site for 100 metal (name rocket) and list all other sites allowing join request
	- if joined: 
		- allow to build (1000 metals to build), max inventory, max crew
		- load and show all members with roles (can load only when built)
		- show "launch" button (can launch only when fueled) (role dependant)
			- can launch with threshold fuel, but excess fuel is used for further travel
		- members management, accept, propote, demote, kick (role dependant)
		- disband site (role dependant)
		- leave rocket (role dependant, all except commander)
		- show rocket chat (with log (log is full line), who did what)
	- button to go to shelter page
	- button to go to wilderness page

## When is space

### Bridge
	- fuel remaining
	- scan (mostly finds nothing)
		- can find new planets (small chance)
			- if land, game successfully end -> hall of fame
		- can find resources (except fuel)
		- can find enemy
	- show chat (with log)
### Cargo
	- jettison cargo
	- eat food (heals)