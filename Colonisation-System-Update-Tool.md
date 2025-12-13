🚧 in progress 🚧


As of build `2.0.8.?` SrvSurvey has an interactive tool to help identify facilities in colonised systems. To launch the tool, from the giant `Colonise` button, hit `Update system...` and it will guide you through various in-game actions whilst actively monitoring journal files to extract as much data as possible. The process is by no means perfect but will at least save you needing to manually key in a bunch of station and body names.

<img width="776" height="506" alt="image" src="https://github.com/user-attachments/assets/67cad114-6357-446b-a907-374210080dda" />

To use this tool you must:
- Have permission to update the system on [Raven Colonial](https://ravencolonial.com/sys) - ie: the system is Open or you are the architect
- Have your Raven Colonial api-key set in SrvSurvey settings, tab: External Data

    <img width="355" height="278" alt="image" src="https://github.com/user-attachments/assets/e4f4048b-c242-48fc-bc46-3e93242473ce" />

This tool can:
- Identify the names of orbital ports 
- Identify the names and locations (parent body) of all other orbital and surface facilities
- Determine the build-types of Odyssey settlements automatically upon docking

This tool cannot:
- Identify the location (parent body) for orbital ports
- Identify the specific build-types of installations, ports or hubs

System architects can look up build-types from the in-game demolish or cancel-construction UIs. See [Identifying facility types](#identifying-facility-types) below for tips if you are not the system architect.

<img width="1047" height="292" alt="image" src="https://github.com/user-attachments/assets/688f573d-dcfc-4eed-bc9f-9da5e854f28c" />


# The identification process

The tool starts by generating fresh journal entries, asking you to fully FSS the system and/or scan the Nav beacon. It will proceed automatically once it detects these.

Next it runs through the following phases to identify facility names and locations by setting them as your ship destination. This is done in the left Nav panel or the system map. The tool window will update as you progress.

<img width="1149" height="414" alt="image" src="https://github.com/user-attachments/assets/da69140b-0c89-429a-bb5f-858c9ae0eab3" />

> Note: the game does not update journal files when *clearing* a target destination. To re-target something you must actively select something else and then re-target the location again.

The phases identify the names and locations of:

1. **Orbital Installations**

    Most names will be known upfront, but should they be remote they may not show in the left Nav panel. Use the system-map target any that remain in this case. Items will be removed from the list as they are targeted and the tool will move to the next phase automatically once locations are known.

    > Note: The game links some installations with invalid body IDs - these cannot be matched automatically.

1. **Orbital Ports**

    Most of these names will be known ahead of time. Like installations, target them in the system-map if not listed in the left Nav panel.

1. **Surface Facilities**

    These names will not be known ahead of time, but you will see them appear in the tool as you progress. Hit Next once you are confident you have targeted all of them.

## Final edits and saving

At this point **all** facilities will be listed in the tool and you are free to update any names, build-types or locations. Hit `Submit` to push data to Raven Colonial, or you may hit `Reload` at any point to start over.

# Identifying facility types

## Odyssey settlements

SrvSurvey can identify Odyssey settlements automatically when docking by triangulating the location and rotation of landing pads relative the settlement origin. This can be done with the tool window open or it will detect if you have docked previously with SrvSurvey running.

If you do not wish to dock at each and every Odyssey settlement, some can be identified by + signs and landing pad sizes. See [the table below](#odyssey-settlements-attributes) for more details.

## Orbital Outposts

TBD ...

## Orbital Ports

TBD ...

## Surface outposts and ports

> Whilst not yet supported, it may be possible to identify dockable surface ports using the same technique as Odyssey settlements in future builds.

## Surface Hubs

Identifying surface hubs is tricky as they cannot be docked at and will start shooting if you approach too close. We can use the economy listed in the left Nav panel to identify their build group, which is enough detail for the sake of modeling the system. A visual comparison will be needed to identify the specific build type. You can confirm they are hubs by `Has appropriate landing pads: Docking offline`:

<img width="663" height="317" alt="image" src="https://github.com/user-attachments/assets/fb419deb-05cb-4327-a539-0ab1605b2530" />

Economy | Build-group | Build-types
--------|-------------|------------
Refinery | Refinery Hub | [Silenus](https://ravencolonial.com/#vis=silenus)
High tech | Scientific Hub | [Athena](https://ravencolonial.com/#vis=athena), [Caelus](https://ravencolonial.com/#vis=caelus)
Colony | Outpost Hub | [Io](https://ravencolonial.com/#vis=io)
? | High Tech Hub | Janus
? | Exploration Hub | Tellus(e)

## Odyssey settlements attributes
Links are to Raven Colonial's [Visual Identification guide](https://ravencolonial.com/vis).

Settlement type | Colony type | +'s | Small | Medium | Large pads
----------------|-------------|-----|-------|--------|-----------
Agriculture #1 | [Picumnus](https://ravencolonial.com/#vis=picumnus) | + | 1 | 0 | 1
Agriculture #2 | [Consus](https://ravencolonial.com/#vis=consus) |  | 1 | 0 | 0
Agriculture #3 | [Ceres](https://ravencolonial.com/#vis=ceres) | ++ | 1 | 0 | 1
Agriculture #4 | [Fornax](https://ravencolonial.com/#vis=fornax) | ++ | 2 | 0 | 1
Agriculture #5 | [Annona](https://ravencolonial.com/#vis=annona) | + | 1 | 0 | 0
Military #1 | [Ioke](https://ravencolonial.com/#vis=ioke) |  | 0 | 1 | 0
Military #2 | [Minerva](https://ravencolonial.com/#vis=minerva) | ++ | 2 | 0 | 1
Military #3 | [Polemos](https://ravencolonial.com/#vis=polemos) | + | 1 | 1 | 0
Military #4 | [Bellona](https://ravencolonial.com/#vis=bellona) | + | 1 | 0 | 0
Military #5 | [Enyo](https://ravencolonial.com/#vis=enyo) | + | 1 | 1 | 0
Extraction #1 | [Erebus](https://ravencolonial.com/#vis=erebus) | ++ | 1 | 0 | 1
Extraction #2 | [Orcus](https://ravencolonial.com/#vis=orcus) | + | 1 | 0 | 1
Extraction #3 | [Aerecura](https://ravencolonial.com/#vis=aerecura) | ++ | 0 | 0 | 1
Extraction #4 | [Mantus](https://ravencolonial.com/#vis=mantus) | + | 0 | 1 | 0
Extraction #5 | [Ourea](https://ravencolonial.com/#vis=ourea) |  | 1 | 0 | 0
Industrial #1 | [Fontus](https://ravencolonial.com/#vis=fontus) |  | 1 | 0 | 0
Industrial #2 | [Palici](https://ravencolonial.com/#vis=palici) | ++ | 0 | 0 | 1
Industrial #3 | [Minthe](https://ravencolonial.com/#vis=minthe) | + | 0 | 1 | 0
Industrial #4 | [Metope](https://ravencolonial.com/#vis=meteope) | + | 1 | 0 | 1
Industrial #5 | [Gaea](https://ravencolonial.com/#vis=gaea) | + | 0 | 0 | 1
High Tech #1 | [Chronos](https://ravencolonial.com/#vis=chronos) | ++ | 1 | 0 | 1
High Tech #2 | [Pheobe](https://ravencolonial.com/#vis=pheobe) |  | 1 | 0 | 0
High Tech #3 | [Asteria](https://ravencolonial.com/#vis=asteria) | + | 1 | 0 | 0
High Tech #4 | [Caerus](https://ravencolonial.com/#vis=caerus) | + | 3 | 0 | 0
Tourist #1 | [Fufluns](https://ravencolonial.com/#vis=fufluns) | ++ | 2 | 0 | 2
Tourist #2 | [Aergia](https://ravencolonial.com/#vis=aergia) |  | 0 | 1 | 0
Tourist #3 | [Comus](https://ravencolonial.com/#vis=comus) | + | 2 | 0 | 1
Tourist #4 | [Gelos](https://ravencolonial.com/#vis=gelos) | + | 1 | 0 | 1

