🚧 in progress 🚧


As of build `?.?.?.?` SrvSurvey has an interactive tool to help identify facilities in colonised systems. From the giant `Colonise` button, hit `Update system...` to launch the tool. It will guide you through various in-game actions whilst actively monitoring journal files to extract as much data as possible.

This tool can:
- Identify the names and locations of all orbital and surface facilities.
- Determine the types of Odyssey settlements automatically upon docking.

This tool cannot:
- Identify the specific build-types of installations, ports or hubs.

System architects can look up build-types from the in-game demolish or rename UIs: 

<img width="435" height="166" alt="image" src="https://github.com/user-attachments/assets/3bbe6cf1-7035-4aa4-85b9-28b30ecaa98f" />

See below for tips if you are not the system architect.

# The identification process

The tool starts by generating fresh journal entries, asking you to fully FSS the system and/or scan the Nav beacon. It will proceed automatically once it detects these in journal files.

Next it runs through the following phases to identify facility names and locations by locking them as your ships destination. This can be done via the left Nav panel or the system map. The tool window will update as you progress.

The phases identify the names and locations of:

1. **Orbital Installations**

    Most names will be known upfront, but should they be remote they may not show in the left Nav panel. Use the system-map target any that remain in this case. Hit Next once you are confident you have targeted all of them.	

1. **Surface Facilities**

    These names will not be known ahead of time, but you will see them appear in the tool as you progress. Hit Next once you are confident you have targeted all of them.

1. **Orbital Ports**

    Most of these names will be known ahead of time. Like installations, target them in the system-map if not listed in the left nav panel.

## Final edits and saving

At this point **all** facilities will be listed in the tool and you are free to update any names, build-types or locations. Hit `Submit` to push data to Raven Colonial, or you may hit `Reload` at any point to start over.

## Identifying facility types

SrvSurvey can identify Odyssey settlements automatically by triangulating the location and rotation of landing pads relative the settlement origin when docking. This can be done with the tool window open or by docking ahead of time.

If you do not wish to dock at each and every Odyssey settlement, some can be identified by + signs and landing pad sizes. See the table below for more details.

> Whilst not yet supported, it may be possible to identify dockable surface ports using the same technique in future builds.



Identifying surface hubs is tricky as they cannot be docked at and will start shooting if you approach too close. We can use the economy listed in the left nav panel to identify their build group, which is enough detail for the sake of modeling the system. A visual comparison will be needed to identify the specific build type.


## Odyssey settlements attributes

aa | bb | cc
--|--|--



