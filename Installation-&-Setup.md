## Prerequisite

- Alfred 5+ with Powerpack
- Earlier versions are still available but will not be supported for long
  - If you have Alfred 4 or earlier, try version [2.0.0](https://github.com/tomy0000000/Coinc/releases/tag/2.0.0)
  - If you're running on macOS 12.2 or earlier, try version [1.3.1](https://github.com/tomy0000000/Coinc/releases/tag/1.3.1)

## Installation

### From Alfred Gallery (Suggested)

1. Go to the [workflow page](https://alfred.app/workflows/tomy0000000/coinc/) and click `Install in Alfred`
2. You're all set, continue to [configure](#Configure)

### Manual install from GitHub

1. Install Python 3
    - Install Homebrew following the [official guide](https://brew.sh/), then
    ```shell
    brew install python
    ```
    - Or install with however you like. Make sure it's version 3.10 or later and the executable is available in `$PATH`
    - If you have no idea what the previous lines mean, you should probably go with the [Alfred Gallery](#from-alfred-gallery-suggested) way
2. Download the latest version from [Releases](https://github.com/tomy0000000/Coinc/releases) and double-click on `Coinc.alfredworkflow` to install
3. You're all set, continue to [configure](#Configure)

## Configure

- Setup the following config value in the workflow user configuration sheet. If you have trouble finding this, follow [this official guide](https://www.alfredapp.com/help/workflows/user-configuration/)

- It is highly recommended to edit `Settings` (only `favorites` for now) using the Setting Method instead of touching the JSON file to prevent errors.

| Name                       | Function                                                     | Default   |
| -------------------------- | ------------------------------------------------------------ | --------- |
| Open Exchange Rates App ID | Credentials to acquire currency rates can be obtained at [Open Exchange Rates](https://openexchangerates.org) for free by signing up for an account. (Don't worry, you can delete the account if you change your mind) |           |
| Base currency              | Your primary, daily-use currency                             | `USD`     |
| Update rates               | Threshold to trigger rates update in seconds                 | `30 mins` |
| Localization               | Localization for decimal separator, find one in [this ICU list](https://www.localeplanet.com/icu), normally looks like `{language}_{COUNTRY}` | `en_US`   |
| Conversion direction       | In what ways would you like the conversion works             | `Both`    |
| Precision                  | Round off position after decimal point                       | `3`       |

## Other Setup

- To use fallback search, you need to add it in `Alfred -> Features -> Default Results -> Fallbacks -> Setup fallback results`

![fallback-search](https://github.com/tomy0000000/Coinc/blob/main/src/images/fallback-search.gif)

- To modify/remove hotkey, double-click on the keyword workflow object

![hotkey](https://github.com/tomy0000000/Coinc/blob/main/src/images/hotkey.gif)