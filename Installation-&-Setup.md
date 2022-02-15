## Prerequisite

* Python 3 installed by Homebrew
  * For advanced user, you can manually change the python3 executable used, but I can't guarantee everything to work as expected
* Alfred 3+ with Powerpack

## Installation

* Install Homebrew following the [official guide](https://brew.sh/)
* Install Python 3 with Homebrew
  ```shell
  brew install python
  ```
  * Normally, any Python 3 should work, open an issue and detail your macOS, Alfred, Python Version if you bump into any problem
* Head over to [Releases](https://github.com/tomy0000000/Coinc/releases), download the latest version
* Double-click on `Coinc.alfredworkflow` to install
* Auto-Update of workflow is enabled by default, but can be toggle by sending query
  * `cur workflow:autoupdate` for enabling Auto-Update
  * `cur workflow:noautoupdate` for disabling Auto-Update
* Setup your `APP_ID` following the [instructions](##Config & Settings), otherwise this workflow won't be able to fetch rates.

## Config & Settings

* Config can be set in [workflow environment variables sheet](https://www.alfredapp.com/help/workflows/advanced/variables/#environment), by pressing `[x]` icon in Alfred Preferences 
* Settings is a json file located at `~/Library/Application Support/Alfred/Workflow Data/tech.tomy.coinc`, sending query `cur workflow:opendata` in Alfred will take you diractly to that diractory
* It is highly recoommanded to edit `Settings` (only `favorites` for now) by using the Setting Method instead of touching the json file to prevent any errors.

| Type     | Name          | Function                                                     | Default                        |
| -------- | ------------- | ------------------------------------------------------------ | ------------------------------ |
| Config   | `APP_ID`      | Credentials to acquire currencies rates, can be obtain at [Open Exchange Rates](https://openexchangerates.org) for free by sign up an account. (Don't worry, you can delete the account if you change your mind) |                                |
| Config   | `BASE`        | Your primary, daily-use currency                             | `USD`                          |
| Config   | `EXPIRE`      | Threshold to trigger rates update in seconds                 | `300`                          |
| Config   | `ORIENTATION` | `DEFAULT`: Show results of both directions<br />`TO_FAV`: Show only base to favorites results<br />`FROM_FAV`: Show only favorites to base results | `DEFAULT`                      |
| Config   | `PRECISION`   | Round off position after decimal point                       | `2`                            |
| Settings | `favorites`   | Favorite conversion list                                     | `["EUR", "CNY", "JPY", "GBP"]` |

## Other Setup

* To use fallback search, you need to add it in `Alfred -> Features -> Default Results -> Fallbacks -> Setup fallback results`

![fallback-search](https://github.com/tomy0000000/Coinc/blob/master/assets/fallback-search.gif)

* To modify/remove hotkey, double-click on the keyword workflow object

![hotkey](https://github.com/tomy0000000/Coinc/blob/master/assets/hotkey.gif)