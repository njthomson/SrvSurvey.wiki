# Frequently Asked Questions
1. [Can SrvSurvey run twice in parallel?](#1-multi-boxing-or-can-srvsurvey-run-twice-in-parallel)
1. [Is there a way to make donations?](#2-is-there-a-way-to-make-donations)
1. [Errors about Diagnostic counts [2, 2, 2, 2]?](#3-errors-about-diagnostic-counts-2-2-2-2)
1. [Locked out of your Raven Colonial systems?](#4-locked-out-of-your-raven-colonial-systems)
1. [Can I change the colours in SrvSurvey?](#5-can-i-change-the-colours-in-SrvSurvey)
1. [Missing bodies in Raven Colonial?](#6-missing-bodies-in-raven-colonial)


## 1. Multi-boxing, or can SrvSurvey run twice in parallel?

Multi-boxing is where you run 2+ copies of the game on the same PC. SrvSurvey **can** help track progress in each account, but the way to achieve this is not so obvious.

**Before you begin:**
- Make sure that setting `Preferred Commander` is set to *"(no preference)"*.
- Make sure you have used SrvSurvey with each account ***individually*** first, with only 1 instance of the game running.

ℹ️ Using the windows OS `runas` command makes multi-boxing reliable, as it prevents the game from clobbering shared files like *status.json* and *market.json*. Multi-boxing can still be done without this but each game is going to clobber these files as you play, which can lead to inaccurate information or overlays temporarily appearing over the wrong game window ℹ️

### ✔ Setting up the `runas` command

> Folder paths below will need to be adjusted for your system.

- Initially you will need to create extra Windows accounts on your PC. This can be done through OS settings but that will want you to tie some email address to it. If you wish to avoid that, run the following in a command console running as admin:
  ```
  net user /add <username> <password>
  ```
  You won't need to log into your PC with this extra account explicitly, though there's no harm if you do. *(You can close the admin console window after this step)*

- Once the account exists you can invoke the game, SrvSurvey or EDMC, etc from a console window started with the command `runas /user:<username> /savecreds cmd` (The */savecreds* option just means you won't have to key in the password every time). Run this now and use this window for the following steps.

- Start the game as this new account to get things initialized. Eg: from that console window run `c:\Program Files (x86)\Steam\steamapps\common\Elite Dangerous\EDLaunch.exe`

- This is a good time to adjust game graphics setting from **Fullscreen** to either **Windowed** or **Borderless**. You may also want to reduce the rendering quality later on if you find the game has frame rate issues.

  <img width="808" height="274" alt="image" src="https://github.com/user-attachments/assets/cd670b80-3d62-4589-9226-f4566cea456f" />

- Complete this initialization by running SrvSurvey and start playing the game for a moment. Eg: from that console window run `d:\SrvSurvey\SrvSurvey.exe` - SrvSurvey may be a bit slow to start up, but will show the Commander name once it is ready.

  You may close SrvSurvey and the game at this point.

- Finally, you should have a convenient way to start up the game as the other account, along with SrvSurvey and any other apps you like to use.

  My preference is to use the following *start-alt.cmd* file to start them all via `runas /user:<username> /savecreds d:\start-alt.cmd`
```
@echo off
start "SrvSurvey" /I "D:\SrvSurvey\SrvSurvey.exe"
start "EDMC" /I "C:\Program Files (x86)\EDMarketConnector\EDMarketConnector.exe"
start "ED" /I "D:\Program Files (x86)\Steam\steamapps\common\Elite Dangerous\EDLaunch.exe"
```

  I then create a desktop shortcut to `runas.exe /user:<username> /savecreds d:\start-alt.cmd` to run this easily.

- ⚠️ A final important note: The game launcher won't start the game it if see's another process already running. The answer to that is to use Min-Ed-Launcher from: https://github.com/rfvgyhn/min-ed-launcher *(this is a super useful tool even without multi-boxing)*. My preference is to use the game's launcher for these extra accounts and Min-Ed-Launcher for my primary account, but there any many good combinations of tools to be tried.

### ✔ Using up the `runas` command

Once set up, start the game via the short-cut described above, or just run:

<img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/32a8072e-5edc-4c7c-b475-276b5412d45d" />

SrvSurvey will attempt to match overlays with the correct game process, but occasionally it gets this wrong. Hit this button then `Float overlays over next window` two or three times until the green box matches the correct game window.

<img width="238" height="130" alt="image" src="https://github.com/user-attachments/assets/d4790697-038d-4b2b-8ab1-e9171db48d75" />

### ⚠ Without using `runas`

**To run twice in parallel:**
- When you then start a 2nd instance of the game, click this chevron button in the top right corner of the main window:

    <img width="238" height="130" alt="image" src="https://github.com/user-attachments/assets/d4790697-038d-4b2b-8ab1-e9171db48d75" />

- Use button `Float overlays over next window` to control which game window overlays attach to. There's a green box above each window to make it really obvious which one has focus:

    <img width="450" height="187" alt="image" src="https://github.com/user-attachments/assets/460cad89-cf9d-4187-97ac-3494d77d077d" />

- Select and hit `Start` for Commander in the other game instance - a 2nd copy of SrvSurvey will begin that is forced to run against only that account.
- You'll then likely need to hit the chevron button in that 2nd SrvSurvey so you can use `Float overlays...` to make this match the other window.
- You can also run `SrvSurvey.exe -fid <fid>` from the command line to force SrvSurvey to watch a specific account.

Everything *should* then work properly but be aware things will act a little glitchy:
- Both game instances write certain things to the same file, like *status.json* - hence when you start an FSD jump it is possible you will see the FSD jumping overlay appear briefly on the other window.
- If you are focused on colonisation, there is a new setting `Suppress non-colonisation overlays` that will help reduce such visual glitches.


## 2. Is there a way to make donations?

If you would like to help with server costs for Raven Colonial or buy me a fresh coffee, donations may be made through [PayPal](https://paypal.me/SrvSurvey) or [Patreon](https://www.patreon.com/SrvSurvey).

Thank you 😎

~ CMDR Grinning2001

## 3. Errors about Diagnostic counts [2, 2, 2, 2]?

If you have installed the Windows App store build and you see an error similar to this (albeit with different numbers):

<img width="473" height="104" alt="image" src="https://github.com/user-attachments/assets/4a958e54-1f1c-4f60-a912-f9d23b159402" />

This can usually be solved by:

- With SrvSurvey not running
- Create folder `%appdata%\SrvSurvey\SrvSurvey\1.1.0.0\`
- Restart SrvSurvey

If the problem remains:

- With SrvSurvey not running
- Delete folder `%appdata%\..\Local\Packages\35333NosmohtSoftware.142860789C73F_p4c193bsm1z5a\LocalCache\Roaming\SrvSurvey\`
- Restart SrvSurvey

This can also be solved by installing and running a GitHub build: https://github.com/njthomson/SrvSurvey/releases/

Once fixed this issue never returns.

*(What's really going on here is: the Windows OS knows this is an App store app and for some reason when reading files from `%appdata%\SrvSurvey\SrvSurvey\1.1.0.0` the OS is silently redirecting it to `%appdata%\..\Local\Packages\35333NosmohtSoftware.142860789C73F_p4c193bsm1z5a\LocalCache\Roaming\SrvSurvey`. This is a problem as when SrvSurvey is removed or you start using the GitHub build, your survey data may be lost. SrvSurvey attempts to correct this by creating the right folders automatically, but it does not always work)*


## 4. Locked out of your Raven Colonial systems?

With Frontier allowing us to change our Commander names, Raven Colonial will now update your systems automatically when you next login. Hit the top/right button, then `Login`

If you changed your Commander name before first logging into Raven Colonial, or you're still blocked in any way - please let me know the following details and I will get you sorted:
- Old Commander name
- New Commander name
- One system name where you are the architect

<img width="786" height="570" alt="image" src="https://github.com/user-attachments/assets/25b5e5f8-6fad-4dc6-bd39-106d1a664deb" />


## 5. Can I change the colours in SrvSurvey?

Yes indeed. SrvSurvey broadly uses orange and light-blue in every overlay, with a darker variant for each. These can be adjusted in Settings. The darker variants are auto-generated when changing the primary or secondary colour:

<img width="175" height="122" alt="image" src="https://github.com/user-attachments/assets/84949666-eca4-4205-899b-2412cefc36c3" />

As of build `2.0.7.86` - if you would prefer more control over the colours used, it is possible to manually adjust colours by editing `%appdata%\SrvSurvey\SrvSurvey\1.1.0.0\theme.json` - changes will take effect when you restart SrvSurvey. You can specify the colours in a number of formats:

- Array of four integers representing ARGB values, each in the range 0-255
- Array of three integers representing RGB values, each in the range 0-255
- An HTML colour string, eg: "#RRGGBB" or "#RRGGBBAA"
- A PRIOR named colour. Eg: `colonise.surplus` can use `green` but `yellow` cannot use `bio.gold`:

  <img width="573" height="288" alt="image" src="https://github.com/user-attachments/assets/c67ec6da-1be0-44ed-b3a6-7108272df2e9" />

- A null value means use the colour from the default theme, which can be seen here: https://raw.githubusercontent.com/njthomson/SrvSurvey/refs/heads/main/SrvSurvey/theme.json


SrvSurvey has the potential to theme virtually any colour used anywhere but not all locations have been hooked up. If there is a particular overlay you would like to theme differently, [create an issue](https://github.com/njthomson/SrvSurvey/issues/new) with a screenshot and a description of which elements you would like to adjust.


## 6. Missing bodies in Raven Colonial?

When planning a system, now that humanity is reached a great distance from Sol, you may occasionally find bodies are missing in Raven Colonial. When a system is unknown to Raven Colonial, it will pull body information automatically once from [Spansh.co.uk](https://spansh.co.uk). *(There is no guarantee Spansh knows about a system necessarily, it only knows what players upload through [EDDN](https://github.com/EDCD/EDDN/blob/master/README.md) - if you are not running an EDDN client such as [EDMC](https://github.com/EDCD/EDMarketConnector/wiki) or [EDDiscovery](https://github.com/EDDiscovery/EDDiscovery/wiki), you are more likely to run into problems like this)*

You can easily view what Spansh has for a system from this link:

<img width="291" height="197" alt="image" src="https://github.com/user-attachments/assets/ec2392fb-496b-4296-a61d-0bb881b04e79" />

When looking at Spansh you want to pay attention to:

<img width="770" height="165" alt="image" src="https://github.com/user-attachments/assets/06f59222-7b24-4ea4-82b1-7f5702eb7a34" />

- The two numbers for bodies - if they do not match, then the system has not been fully mapped *(as far as Spansh knows, how much a system has been mapped according to the game is not relevant)*
- The date the system was last updated - if it was prior to when Odyssey was released, May 19th 2021, Spansh will not know if some bodies are landable and/or have bio signals.

### Updating Raven Colonial bodies from Spansh

If you find Spansh has better information than Raven Colonial, you can easily manually re-import body data by hitting `Import bodies` from the `Add` sub-menu:

<img width="283" height="223" alt="image" src="https://github.com/user-attachments/assets/8c57f577-3bf4-4109-b5d9-2b65e58c5c40" />


### Updating Spansh body data

If you find that Spansh is missing body data, you can update it by:
- Make sure you are running an EDDN client like [EDMC](https://github.com/EDCD/EDMarketConnector/wiki) or [EDDiscovery](https://github.com/EDDiscovery/EDDiscovery/wiki), and their settings are configured to be uploading to EDDN.
- FSS the whole system. *(No need for DSS at this point)*
  - Spansh usually needs only a few minutes to receive and process fresh data. *(The search indexer needs a few hours to update, but the page linked from Raven Colonial will update faster than that)*
- Once you see Spansh has updated, use `Import bodies` from the `add` sub-menu (see [above](#Updating-Raven-Colonial-bodies-from-Spansh))

- **NOTE:** the game will not allow you to FSS a system twice. If you already FSS'd a system, there are some options you can try:
  - If you need just a few bodies, you can try DSS'ing them.
  - Ask a friend, running an EDDN client, to FSS the system
  - If the system has a Nav Beacon *(which needs the primary port to be built)*, scanning the Nav Beacon will generate fresh journal entries that will do the trick.

### If all else fails...

There is a fall-back mechanism built into SrvSurvey that can update Raven Colonial directly. *(This bypasses EDDN. It is better for our community that EDDN is fed accurate information, but if nothing else works - this will get you unblocked)*

Once you have fully FSS'd a system, hit `Update system bodies` from the giant Colonize button:

<img width="267" height="402" alt="image" src="https://github.com/user-attachments/assets/5acda042-8e0c-43af-be70-94a89cc7fdde" />

