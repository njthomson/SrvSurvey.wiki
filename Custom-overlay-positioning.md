## Moving the overlay windows

As of build `1.1.0.13` it is possible to manually reposition any of the overlay windows in SrvSurvey by editing a settings file.

The file can be found at: `%appdata%\SrvSurvey\SrvSurvey\1.1.0.0\plotters.json`. Modifications will take effect in real time.
> Note: All plotters can be disabled through various settings.

## File format

Overlays can be re-positioned relative to the edge of the game window: "\<horizontal> , \<vertical> , \<opacity>".

Alternatively, use `os` to position any overlay relative to your OS desktop rather than the game window.

- Horizontal: `[ left | center | right | os ] : < +/- pixels >`
- Vertical: `[ top | middle | bottom | os ] : < +/- pixels >`

> Negative numbers are supported and will result in overlays positioned outside of the game window.

It is also possible to override the opacity per overlay with a decimal number between 0 and 1. When not specified, standard opacity setting will be used:
- Opacity: `< decimal number between 0 and 1 >`

    Eg:
    ```
        "PlotGuardians": "left:8, middle:0, 1",
   "PlotGuardianStatus": "center:0, top:8, 0.5",
    ```

## Default values
```
{
        "PlotBioStatus": "center:0, top:8",
    "PlotFlightWarning": "center:0, top:90",
              "PlotFSS": "center:0, top:8",
         "PlotGrounded": "right:20, middle:0",
        "PlotGuardians": "left:8, middle:0",
   "PlotGuardianStatus": "center:0, top:8",
   "PlotGuardianSystem": "left:10, top:8",
       "PlotPriorScans": "left:8, middle:0",
            "PlotPulse": "left:8, bottom:8",
           "PlotRamTah": "right:8, middle:0",
  "PlotSphericalSearch": "right:8, top:8",
        "PlotSysStatus": "left:8, bottom:44",
      "PlotTrackTarget": "center:440, top:20"
}
```

## All the overlay windows (aka plotters)

These are all the overlay windows and when they appear:

- `PlotBioStatus` Appears when near a planet with bio signals. Default location is center top.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/73a7a667-2e2a-4300-a222-e453a1b801a6)

- `PlotFlightWarning` Appears when near a planet with gravity higher than the setting. Default location is center top, below other center top overlays.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/c3c80173-d53e-43dd-ba45-bba3e90ed7ca)

- `PlotFSS` When performing FSS of a system. Default location is center top.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/d683cb62-cac4-4b99-9e2b-0f8453cc3a17)

- `PlotGrounded` Appears when at the surface of a planet with bio signals. A second overlay will appear when there are tracked locations. Default location is right middle.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/f1eeb403-96cc-4ab6-8ad9-c2c283d7e64c)

- `PlotGuardians` Appears when within 4km of a Guardian Ruins or Structure. Default location is left middle.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/c4268ec8-ffc2-40c9-8124-271ef0154585)

- `PlotGuardianStatus` Appears when within 4km of a Guardian Ruins or Structure. Default location is center top.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/84fb7bd8-10b8-4c30-a7d0-1e3f3fe8f059)

- `PlotGuardianSystem` Appears when in a star system with Guardian Ruins or Structures. Default location is left top.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/5a13ed2f-4911-456b-b417-f6143556b2b1)

- `PlotPriorScans` Appears when near a planet where Canonn has data of bio signals. Default location is left middle.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/8f8e178d-cfd2-4f19-9a18-da1a07b428a6)

- `PlotPulse` Appears the whole time SrvSurvey is running. Default location is left bottom.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/f35d5724-166b-474c-8e04-1c117acf14c1)

- `PlotRamTah` Appears when within 4km of a Guardian Ruins or Structure if you have either Ram Tah mission active. Default location is right middle.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/6baa13ef-aced-4585-a2d0-4f5f287a0138)

- `PlotSphericalSearch` Appears in the Galaxy Map if you have activated *Spherical limit searches*. Default location is top right

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/0f4cdcaa-d3cc-4d98-9ded-b020c4f96daa)

- `PlotSysStatus` Appears after "honking" a star system. Default location is left bottom.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/a7ffdcdd-20c0-428f-876e-d03f22197c63)

- `PlotTrackTarget` Appears when near a planet if you have set target lat/long co-ordinates. Default location is left of center top.

    ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/b73266a2-3382-45df-bb84-092d924ab1d3)
