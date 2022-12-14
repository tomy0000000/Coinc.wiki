## Prerequisite

- Alfred 3+ with Powerpack
- Version 2.0.0+: Require Python 3
  - If you're running macOS 12.2 or older, you can keep using [v1.3.1](https://github.com/tomy0000000/Coinc/releases/tag/1.3.1)
- Version 3.0.0+: Require Alfred 5 + Python 3.10
  - If you're running Alfred 4 or older, you can keep using [v2.0.0](https://github.com/tomy0000000/Coinc/releases/tag/2.0.0)

## Installation

- Install Python 3
  - If you have already installed it, you can skip this step. Just make sure you place it somewhere available in `$PATH`
  - If you don't know what the previous line means, follow these steps
    - Install Homebrew following the [official guide](https://brew.sh/)
    - Install Python 3 with Homebrew
      ```shell
      brew install python
      ```
- Download the latest version from [Releases](https://github.com/tomy0000000/Coinc/releases)
- Double-click on `Coinc.alfredworkflow` to install
- Auto-Update of workflow is enabled by default but can be toggled by sending a query
  - `cur workflow:autoupdate` for enabling Auto-Update
  - `cur workflow:noautoupdate` for disabling Auto-Update
- Setup your `APP_ID` following the instruction below. Otherwise, this workflow won't be able to fetch rates.

## Config & Settings

- Config can be set in [workflow environment variables sheet](https://www.alfredapp.com/help/workflows/advanced/variables/#environment) by pressing the `[x]` icon in Alfred Preferences
- Settings is a JSON file located at `~/Library/Application Support/Alfred/Workflow Data/tech.tomy.coinc`, sending query `cur workflow:opendata` in Alfred will take you directly to that directory
- It is highly recommended to edit `Settings` (only `favorites` for now) using the Setting Method instead of touching the JSON file to prevent errors.

| Type     | Name          | Function                                                                                                                                                                                                               | Default                               |
| -------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Config   | `APP_ID`      | Credentials to acquire currency rates can be obtained at [Open Exchange Rates](https://openexchangerates.org) for free by signing up for an account. (Don't worry, you can delete the account if you change your mind) |                                       |
| Config   | `BASE`        | Your primary, daily-use currency                                                                                                                                                                                       | `USD`                                 |
| Config   | `EXPIRE`      | Threshold to trigger rates update in seconds                                                                                                                                                                           | `300`                                 |
| Config   | `LOCALE`      | Localization for decimal separator, find one in [this ICU list](https://www.localeplanet.com/icu), normally looks like `{language}_{COUNTRY}`                                                                          | (empty, means using system's setting) |
| Config   | `ORIENTATION` | `DEFAULT`: Show results of both directions<br />`TO_FAV`: Show only base to favorites results<br />`FROM_FAV`: Show only favorites to base results                                                                     | `DEFAULT`                             |
| Config   | `PRECISION`   | Round off position after decimal point                                                                                                                                                                                 | `2`                                   |
| Settings | `favorites`   | Favorite conversion list                                                                                                                                                                                               | `["EUR", "CNY", "JPY", "GBP"]`        |

## Other Setup

- To use fallback search, you need to add it in `Alfred -> Features -> Default Results -> Fallbacks -> Setup fallback results`

![fallback-search](https://github.com/tomy0000000/Coinc/blob/main/assets/fallback-search.gif)

- To modify/remove hotkey, double-click on the keyword workflow object

![hotkey](https://github.com/tomy0000000/Coinc/blob/main/assets/hotkey.gif)
