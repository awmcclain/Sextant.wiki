_If you need to manually set up Sextant commands, please see the wiki page on [setting up sextant commands](https://github.com/awmcclain/Sextant/wiki/Setting-up-Sextant-Commands-from-VoiceAttack)_

## Currently supported commands

Note that in addition to commands you issue via VoiceAttack, Sextant also responds to events in game, such as a scan completing or jumping into a new system, as well as a few other hidden surprises.

**Note: Surface scanning is optional. Once you've FSS scanned all of the high-value planets in the system, you may continue without surface scanning.**

## Planning your expedition

### `take_a_detour`
Once you've targetted your final desitnation, ask Sextant to find high-value systems along the way. You can also say "Take a detour within X light years" to quickly refine the number of systems you're looking for.

### `fewer_systems`
Look up another detour that's closer to your route, resulting in fewer stops in the expedition. You can also say "Take a detour within X light years".

### `more_systems`
Look up another detour that's farther from your route, resulting in more stops in the expedition. You can also say "Take a detour within X light years".

### `plan_expedition`

Manually import Road to Riches route data from clipboard, and respond with a breakdown of the expedition, detailing the number of planets, their classifications and the total number of systems.

### `extend_expedition` 

Similar to `plan_expedition`, import Road to Riches route data from clipboard, and add systems to the existing expedition

### `cancel_expedition`

Permanently delete all route data, use with caution.

## Progressing through your expedition

### `find_next_system` 

Open the galaxy map, enter the next system that you need to scan and search for it. The galaxy sub navigation menu for creating a route to the system will be open, but you will need to manually select it to create the route. 

**Note: surface scanning is optional. Once you've discovered all of the high-value planets in the system, `find_next_system` will point to the next system in the expedition.**

If you've completed a detour, this command will finish with your original destination.

### `next_scan`

Sextant will respond with the next planet in the system that needs to be scanned.

### `scans_remaining`

Sextant will respond listing all planets in the current system still need to be scanned.

## Information about your expedition

### `expedition_progress`

Sextant will respond with a breakdown of the expedition: how long it has been in progress, the number of systems remaining, your percentage completed, and how much you've made. 

### `get_next_system` 

Sextant will respond with the name of the next system needing to be scanned

## Adjusting your expedition

### `skip_system`

Tells Sextant to mark the current system as scanned (even though it might not be)

### `rescan_system` 

Tells Sextant to mark the current system as needing surface scans. For example, if for some reason sextant thinks a system does not need any surface scans, but you do (eg: due to death).

### Other commands

### `hello`

Testing command, sextant will respond with a greeting.

### `clear-comms`

Tells Sextant to stop talking