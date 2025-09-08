# Frequently Asked Questions
1. [Can SrvSurvey run twice in parallel?](#1-can-srvsurvey-run-twice-in-parallel)
1. [Is there a way to make donations?](#2-is-there-a-way-to-make-donations)

## 1. Can SrvSurvey run twice in parallel?

This is called "multi boxing" where you run 2 copies of the game on the same PC. SrvSurvey **can** help track progress in each account, but the way to achieve this is not so obvious.

#### Before you begin:
- Make sure that setting `Preferred Commander` is set to *"(no preference)"*.
- Make sure you've used SrvSurvey with each account ***individually*** first.

#### To run twice in parallel:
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

