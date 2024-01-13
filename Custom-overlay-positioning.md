## Moving the overlay windows

As of build `1.1.0.11` it is possible to manually reposition any of the overlay windows in SrvSurvey by editing a settings file.

The file can be found at: `%appdata%\SrvSurvey\SrvSurvey\1.1.0.0\plotters.json`. Modifications will take effect in real time.

## File format

Overlays can be re-positioned relative to the edge of the game window: "\<horizontal> , \<vertical> , \<opacity>"
- Horizontal: `[ left | center | right ] : < +/- pixels >`
- Vertical: `[ top | middle | bottom ] : < +/- pixels >`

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