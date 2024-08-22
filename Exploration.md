# :construction: _coming soon_ :construction:

# Exploration

> TODO: add a summary picture

SrvSurvey has a number of overlays to help explorers out in the black:

- [Body Info](#Body-Info) - displays information about a target body.
- [Extended FSS Info](#Extended-FSS-Info) - shows data about bodies detected during FSS scans, in the order they are discovered.
- Galaxy map preview - displays minimal information from EDSM about the next hop and final destination.
- FSD jump info - shows extended information about the next system when FSD jumping.

All overlays can be disabled individually in settings.

## Body Info

Shows a concise summary about the current body. Appears in the top-left when the current destination is a body in the current system or some POI on a body. It will be visible when in the System Map, when DSS'ing a body or when in super-cruise or orbital-glide around a body.

> TODO: add picture of this

There are 3 settings:
- Show/hide in System map
- Show/hide when in orbit around a body
- Hide when within 200ly of Sol. As this is primarily an exploration feature, it can be tiresome to keep seeing it when flitting around inside the bubble. Use this setting to make it stay hidden unless out in the black.


## Extended FSS Info

Appears top-left when FSS'ing a system, augmenting the existing top-center overlay. Shown in the order they are discovered, this overlay shows:
- The body type and short name.
- An estimate for the current scan value, plus the value if DSS'd (including the 10% efficiency).
- How many bio signals are present.
- Bodies "first discovered" are marked with a `*` prefix.
- Terraformable bodies are marked with `T`
- Land-able bodies are marked with an `L`

> TODO: Add a picture of this

Bodies with a potential scan value under 10k credits are automatically hidden, unless they have bio signals. Bodies with a scan value above the setting "*skip bodies with estimated value*" will be highlighted.

![image](https://github.com/user-attachments/assets/aa4209c9-10fe-4a78-a847-97c3bab05db9)


## more ...