# Surveying Guardian Ruins

**Whilst a little out dated, see SrvSurvey in action [with this video](https://photos.onedrive.com/share/A8DE3BF2C01304C4!312081?cid=A8DE3BF2C01304C4&authkey=!AOxR529bMUZbMmw&ithint=video&e=RZA90Y).**

SrvSurvey adds a number of overlays to help navigate and survey Guardian Ruins and Structures:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/89b1445f-9bb2-4029-b79e-779663c96488)


The goal for surveying Guardian Ruins is to measure site and Relic Tower headings, plus record which specific Items and Relic Towers are present or missing. SrvSurvey triggers from in-game actions to capture survey data so you do not need to put down your game controller, hotas, etc. This works by toggling cockpit mode or switching between fire-groups.

> **IMPORTANT**: It is necessary that you have **3 fire-groups** defined for your Ship or SRV. It does not matter what devices they control, simply that they exist.

> **WARNING**: It is highly recommended to keep the landing gear **down** whilst surveying. Accidentally hitting boost so close the ground is usually a terminal and expensive mistake.

## Measuring Site headings:

If not already known the heading of a Guardian ruins can be measured by aligning your ship with the specific buttress shown per site:
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/929b29b8-bfcd-459e-ad0c-fcae197d4e9d)

To help align your ship with precision SrvSurvey will overlay an aiming grid in the center of your screen. Align the inner vertical bars with the **back** of the buttress and the outer bars with the **front** of the buttress, using parallax check the left and right sides are equally spaced. You may need to shift your ship left or right a little to make them line up evenly.

Once in position toggle cockpit mode twice, one second apart, and SrvSurvey will record the current heading and remove the aiming grid.
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/14396ed9-e269-4833-9f41-b6aeffe4b3fc)

  
## Surveying which Items are present or missing:

To record which Items or Relic towers are present or missing move your ship or SRV (always the green circle in the center of the map) close to each **blue** icon, getting close enough for a blue circle to appear around it. The expected type and name will be shown at the bottom of the map. Some items are quite close together requiring care to ensure you're recording the right one.
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/4c691e21-50ff-41a1-a739-83601cff1bf3)

SrvSurvey knows the location from journal files only as fast as Elite Dangerous updates them, which can be slow according to documentation ...

> The latitude or longitude need to change by 0.02 degrees to trigger an update when flying, or by 0.0005 degrees when in the SRV

... which is unfortunate when surveying. Toggling ship functions like ship lights or night vision will force Elite Dangerous to update those files and SrvSurvey will then update accordingly.

Switch fire-group depending on if the Relic Tower or Item is present, missing or empty and toggle cockpit mode twice, one second apart. The exact timing depends on how quickly Elite Dangerous updates journal files, so the text `(toggle cockpit mode once to set)` will turn blue when the first toggle is detected and orange again after 2 seconds.
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/569fc13e-b226-4a5e-80c4-7c43ed75af58)

Change the fire-group as follows.

- Fire-group **A** : Item or Relic Tower is **present** at this Ruins.
- Fire-group **B** : Item or Relic Tower is **missing** at this Ruins.
- Fire-group **C** : Choose this if the Item is missing but there is a glowing "puddle" on the ground where it would have been. (This is not a valid option for Relic Towers)

When choosing fire-group C it is highly recommended to relog at that location to confirm the Item really is missing. Empty puddles are uncommon and it is common for the item in question simply to roll off before you arrive. If there is no Item immediately visible after logging back in - the puddle really is empty.

The map icons change color based on their status. Relic Towers icons are larger, Items smaller.
- Solid orange : Item or Relic Tower is **present**.
- Solid red : Item or Relic Tower is **missing**.
- Solid yellow : Empty puddle with missing Item.
- Dotted/broken blue : status unknown.

The top of the map shows the count of how many Relic Towers and Item locations still need to be surveyed, which will change to orange when the survey is complete.

As the game allows us to scan Relic Towers with a Composition Scanner, a Relic Tower will be marked as **present** if scanned this way.

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/f320aef2-fd63-44d5-a713-d5ccfef5554f)

You can load past surveys in the `Ruins map` off of the main window.

## Measuring Relic Tower headings:

The heading of a Relic Tower is the direction both **double** large triangle sides are pointing, hence we can measure that heading by directly facing the side with a **single** large left facing triangle:
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/0637cb6f-5435-45a7-8442-c93cc9d33634)

SrvSurvey will show an aiming assistance overlay if you switch to the Profile Analyzer.
- Use the short horizontal bars near the Ancient Relic, lining them up equally with the vertical grooves. You will need to move left or right and re-aim to make them equally spaced:
  ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/9b317f94-364f-46ea-8656-2464197c459a)

- Use the long vertical bars against the vertical grooves to gauge if the Relic Tower is leaning, which would be an inaccurate measurement. If in doubt, aiming where these rocks join is equivalent to the Relic Tower center and does not change when they lean. It is important **not** to move your feet whilst changing your aim.
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/b412a785-56e5-4956-b482-5880329c437d)

When you are satisfied you are aiming correctly - toggle **suit shields** twice, one second apart, to record your current heading as the Relic Tower heading. Your current heading will be visible this whole time in the top overlay and the recorded heading will be shown once it is known:
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/7c1a016f-6d3b-4b32-a500-fb2364adcdb1)


# Finding Ruins and Structures

From the button `All Guardian Sites` you can see a table of known Guardian Ruins, Structures and Beacons, sorted by distance from your current location or any other known star system.

The table can be sorted by clicking column headers, and filtered by arbitrary text, site types or which sites you have visited:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/a987cb61-9c79-4022-b388-796e6b559fbb)

Right click a row for more options, such as copying the system name/co-ordinates, to view the survey map for that specific site, or open the folder with screenshots for that body (requires SrvSurvey to be processing screenshots, [see more details here](https://github.com/njthomson/SrvSurvey/wiki#screenshot-conversions)).

# Reviewing Surveys

From the main window `Survey Maps` button you can view any of your previous surveys, or see the template of all items for each type of ruins. Use the top drop-downs to select specific site types, then specific sites you have visited.

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/1a10dc39-4226-4369-90bf-098770cf0da8)


