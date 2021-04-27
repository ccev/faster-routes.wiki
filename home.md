# Improving your MAD routes: A quick write up

## 1. Understanding Pogo mechanics

Most stuff we're scanning is based on GMOs (GetMapObjects). GMOs contain so much valuable data that it's easier to list what we map that's not based on them: Quests and IV Mons. Everything else comes from GMOs: Stops, Gyms, Wild/Nearby/lure mons, spawnpoints, raids, you name it.

GMOs are usually sent every 5 seconds. They contain a list of Level 15 S2 Cells, with each cell containing info about wild_pokemon, nearby_pokemon and forts. (also some more fields but they're useless)

![](https://media.discordapp.net/attachments/523253670700122144/836589347444228106/unknown.png)

What you see in this picture is MADmin with Cellupdates enabled and a Mon route. In the settings I set the Mon visual radius to 510m. A green cell means that a recent GMO contained that cell.

A GMO will always contain all cells that are within ~500m of your position. However, far away cells might not always come with all data. Exceptions:

### wild_pokemon

- Sent within ~70m of your position
- I'm not sure what cell level these are based on, but they're pretty small

### nearby_pokemon

I divide nearby_pokemon in 2 categories: nearby_stop and nearby_wild.
- nearby_stop mons are sent within ~50m of a Pokestop. This is true for all Pokestops that ar contained in the GMO
- nearby_cell mons are sent if 2 conditions are met: That L15 cell is within 180m of your location AND there's not enough nearby_stop mons in them. I'm not sure about the nearby_stop limit, but I've seen cells with 2 stops sending nearby_cell mons. But I also saw some cells with 1 Stop in them not sending nearby_cell mons, because that stop had a huge spawn cluster near it.

Everything else is contained in the ~500m range. I know that this might be confusing at first, so here's a little graphic that might help:

![](https://media.discordapp.net/attachments/523253670700122144/836600933814894622/unknown.png?width=749&height=748)

## A note on ranges

Ranges WILL vary. MAD is likely using values that are smaller than what's correct for your locations. For example, the range I'm seeing cells in is around 510-520 meters, while MAD is using 490m to calculate raid_mitm routes. It's pretty easy to find out your correct range for all cells by looking at MADmin, but for wild_mons and nearby_wild mons there's no good way to find out the correct ranges. Go look into it if you want to have perfectly optimized routes, but using 67m and ~175m should be good for most cases.

# MADmin tools

I mentioned this a bit already. Unfortunately, MADmin lacks a few features that would be cool for route editing, but there's some workarounds:

- In the settings (gear icon) you can define a custom visual radius for mon routes
- Enable Cellupdates to view Level 15 cells (If they don't show for a certain area, send a worker there and they should be updated)
- Only mon routes can be edited on the map. So if you want an optimized raid route, it's best to create a temp mon route, edit that and copy it into a raid area
- Of course, you can enable Spawnpoints, Stops and Gyms. Cellupdates also show whether or not a worker saw a nearby_cell mon in them before.

# Route editing

faster_routes readme has some info about editing routes already, that can be applied to other routes as well:

- MAD-calculated routes can usually be optimized by 20-40%. (which is huge)
- ALWAYS edit your routes manually. This takes some time and focus but is 100% worth it. There's no algorithm that does a routecalc better than a human
- I scan for more than 2 years now. I don't care about common 100% trash anymore, so I try to optimize for Unown and 100% relevant mons. Everything I write here follows the same goal. 
- When editing a route, make sure to enable other nearby route so you don't accidently cover duplicate areas

## Mon routes

For optimizing mon routes I recommend the following workflow:
- Use eventwatcher and use madmin to delete old spawnpoints. If you've not been using eventwatcher for the past ~year, delete all spawns and re-init. Whn running a new init, be generous with your fence and cover way more than what you intend to scan
- Use this repo. Readme should have everything you need
- When the route is in madmin, set the mon visual radius to 67, show DEFAULT spawnpoints and edit it. Make sure that you minimize overlap by deleting useless positions and covering them with nearby positions.
- You're also safe to ignore any geofence boundaries you previously set. Just try to cover as many spawnpoints as possible, even if they're slightly outside of your fence. If you see big clusters way outside of your fence, why not also use 1-2 positions to cover these?
- You should try and aim for 30-40 routepoints per device for great DSTs. Up to 60 is also fine. Not more than 70-80.

## Raid routes (or nearby routes for urban areas)

Probably overlooked by many, but with nearby mons, raid routes are great to cover huge areas. I had a 47-point MAD-calculated route that I got down to 35 points with manual editing. It covers around 100km² and gets me about 5000-6000 non-iv mons per hour, just as a side-product. Again, that's 5k mons/hour with 35 routepoints.

Here's the workflow I used:
- You don't really need a spawnpoint init here. After a while, It should have already seen all needed spawnpoints itself
- Enable Cellupdates, Stops, Gyms in MADmin. Set Mon visual route to 510m (maybe less or more for you)
- Create a mon area there
- Go to MADmin and build the raid route from ground up. It was just 35 points for me, so pretty easy. I was able to place the positions so they can also cover cluster spawns and/or good amount of cells sending nearby_cell mons. I was also able to cover most Stops, maybe even more than what MAD did with 12 addition positions.
- When you're done, you can copy the coordinates from the area settings. You can then use Tabbomat's script to let the area run through ortools, but I copied it straight to the raid area.
- After a few days, you might want to run a quick spawnpoint init for covered nearby_cell cells, so iv_mitm work well with them.

## Nearby routes (for rural areas)

I don't really recommend optimizing routes for nearby mons, but personally, they're good for me. I have a surplus of devices and live in a rural area. So this allows me to cover a huge area near me. I'm not 100% sure how many mons it gets me, but it's only a couple hundred per hour, maybe like 300-500.

Nearby optimized routes are very unique per area. Depending on your setup and priorities, you will have to think of good route setups yourself. My workflow looked like this:
- I didn't want to run a spawnpoint init for the huge area, so What I first did was place a route so that it covers all L15 cell with possible spawns in them (with a 180m, nearby_cell range)
- Then I enabled Cellupdates, Stops and DEFAULT Spawns and set the Mon visual radius to 180m
- I drew a route in a way where it covers all cells with nearby_cell mons in them. I sometimes changed the visual radius to 70m or 510m to optimize IV scans and nearby_stop scans.
- Within this area, I had one small "resort"/tourist attraction. It has a good amount of Stops and Spawns. So I first placed a few positions so that it covers as many stops and nearby_cells as possible and then used a few extra positions to roughly cover some bigger clusters.

![](https://media.discordapp.net/attachments/523253670700122144/836604608859602974/unknown.png?width=1325&height=748)
(the worker begins from the south-west, visual radius is 70m). Most stops and spawns are along the coast, so I placed some positions on land to cover all stops and nearby_cells and then put some extra locations along the coast.

![](https://media.discordapp.net/attachments/523253670700122144/836606227156828180/unknown.png?width=915&height=748)
This is an area with just a few stops. I cover as many nearby_cells with 180m as possible