Colonizing the galaxy is much easier using SrvSurvey integrated with https://RavenColonial.com. Once enabled these systems will auto track cargo needed across many projects, whether working solo in groups or using Fleet Carriers. It works best if everyone runs SrvSurvey but for those who aren't, most operations can be done [manually on the website](https://RavenColonial.com#about=build).

The primary feature for Colonization in SrvSurvey is a "shopping" overlay, showing what is needed, what you have on your ship and what is already loaded on linked Fleet Carriers:

![image](https://github.com/user-attachments/assets/409e2117-2625-4cdd-8b78-fa4a2e51c31c)

## The basics

Colonization features can be enabled and accessed through the giant :construction: `Colonize` button on the main SrvSurvey window. This is how you can view your current build project(s), refresh local data and most importantly - create a new project. It will light up blue when there is something interesting to do. There are more options in the `External Data` in Settings.

![image](https://github.com/user-attachments/assets/94a087be-0678-4740-9206-efbe8accd901)

The shopping overlay will appear any time you enter any Commodities Market or when docked at any construction site. If you have key-chords enable, press `ALT`+`S` to force this overlay to appear at any time. What cargo needs are shown depends on how many projects you have and where you are, more on this in [Working with many Projects](#working-with-many-projects) below.


## Creating a Project

Whilst it is possible to create projects on https://ravencolonial.com it is strongly recommended to create them using SrvSurvey, as it will have access to the `MarketID` and other details from the journal file.

To begin you must be docked at a construction site. Choose `New project ...` from the giant :construction: `Colonize` button on the main SrvSurvey window. The following will appear:

![image](https://github.com/user-attachments/assets/d3004eca-a3ac-454f-93f6-6c0adce4c480)

- Choose the build type from the drop-down, which will filter orbital or ground sites depending on where you are.
- A project name will be suggested but you may change it.
- The architect name will default to your Commander, but this may not necessarily be correct.
- Notes can be any free form text.

If you're not sure about the architect or build type enter `Construction Services` in the game a look at the right hand side: 

![image](https://github.com/user-attachments/assets/8ab88ae2-205c-4cda-93ea-84faef3b2cb9)

When ready create hit the `Create` button and the project page on https://ravencolonial.com will open. [See guidance about this page](https://ravencolonial.com/#about=build).


## The Shopping Overlay

Colours and symbols are used to indicate relevant conditions:

| Column | Condition|
|--|--|
| Need | How much of the item is needed
| FCs | How much of this item are tracked on linked Fleet Carriers, see [Working with Fleet Carriers](#Working-with-Fleet-Carriers) below. This will be hidden when there are no linked FCs.
| Have | How much of this item is in your ships cargo hold

![image](https://github.com/user-attachments/assets/519ae47a-2523-4fd9-8519-ff6473ecfd1c)

| UI treatment | Condition|
|--|--|
| Red with ❌ | Needed items are not sold in the current market place
| Blue | Your ship has this item in cargo
| Green with ✔️ | Your ship has the required amount in cargo
| Green with ✋ | Your ship has an excess in cargo
| Green with +N | Linked Fleet Carriers have an excess of this item
| Red with -N | Linked Fleet Carriers are short by this amount

## Working with many Projects

The shopping overlay will show different cargo needs depending on where you are:
- When docked at a construction site: the overlay will show cargo needs for that specific site, whether it is tracked or not.
- If in a system with tracked projects: it will show aggregate needs for just that system, with title "*N local projects:*"
- Otherwise it will show aggregated needs for all projects in all systems, with title "*N total projects:*"

![image](https://github.com/user-attachments/assets/e2ff0749-926a-4cd0-a360-4f177b89a1ca)

It is likely you may have multiple projects but you only want to focus on one at time. Marking a project as **primary** tells SrvSurvey to only show cargo needs for that project.
- When docked at a construction site, from the giant :construction: `Colonize` button on the main SrvSurvey window: use `Set primary` or `Clear primary` as needed.
- This can also be done on the project's page at https://ravencolonial.com, but be sure to Refresh colonization data afterwards.

Occasionally you may dock at a construction site tracked by other commanders. You will see a message "*⚠️ Not a member of this project*" in such cases, and can open the page for this project from the giant `Colonize` button on the main window.

## Working with Fleet Carriers

:construction: _more details coming soon_ :construction:
