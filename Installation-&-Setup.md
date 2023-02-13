## Prerequisite

- Alfred 5+ with Powerpack
- Earlier versions are still available but will not be supported for long
  - If you have Alfred 4 or earlier, try version [2.0.0](https://github.com/tomy0000000/Coinc/releases/tag/2.0.0)
  - If you're running on macOS 12.2 or earlier, try version [1.3.1](https://github.com/tomy0000000/Coinc/releases/tag/1.3.1)

## Installation

### From Alfred Gallery (Suggested)

Note: The workflow is still under review. Please install it from the GitHub release at the moment.

1. Go to the [workflow page](https://alfred.app/workflows/tomy0000000/coinc/) and click `Install in Alfred`
2. You're all set. Continue to [configure](#Configure)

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

Setup the following config value in the workflow user configuration sheet. If you have trouble finding this, follow [this official guide](https://www.alfredapp.com/help/workflows/user-configuration/)

| Name                       | Function                                                     | Default   |
| -------------------------- | ------------------------------------------------------------ | --------- |
| Open Exchange Rates App ID | Credentials to acquire currency rates can be obtained at [Open Exchange Rates](https://openexchangerates.org) for free by signing up for an account. (Don't worry, you can delete the account if you change your mind) |           |
| Base currency              | Your primary, daily-use currency                             | `USD`     |
| Update rates               | Threshold to trigger rates update in seconds                 | `30 mins` |
| Localization               | Localization for decimal separator, find one in [this ICU list](https://www.localeplanet.com/icu), normally looks like `{language}_{COUNTRY}` | `en_US`   |
| Conversion direction       | In what ways would you like the conversion works             | `Both`    |
| Precision                  | Round off position after decimal point                       | `3`       |

## Optimize

This step is totally optional, but you might find some great examples to make Coinc best fit for you.

### Fallback search

Configure Coinc as part of your default Alfred action. This can be helpful if you often forget to type the `cur` prefix.

![Fallback search](https://user-images.githubusercontent.com/23290356/218051660-bb874a9a-7069-4b66-9183-7e24b3bda46b.gif)

### Customized Hotkey

If you don't like the default `⌥-C` hotkey, you can change it by double click on the workflow object.

![Customized hotkey](https://user-images.githubusercontent.com/23290356/218051695-f12f04eb-120b-4d2f-b054-1de1321b7ab5.gif)

### Symbols Trigger

Execute the `cur-index` command, Coinc will create a bunch of alias trigger that match the currency symbols as you type

![Symbols Trigger](https://user-images.githubusercontent.com/23290356/218035972-bb42c256-b51b-493c-96b8-f2c6594c1bbf.gif)

### Customized Trigger (Alias)

More often than not, different country has their notation for currency, and Coinc have you covered.

Use `cur-alias <custom-alias> <currency-name-or-code>` to add a custom mapping

![Add alias](https://user-images.githubusercontent.com/23290356/218059184-9bf031cb-6709-4dd8-9f4e-3ca6e5820c72.gif)

If you changed your mind, use `cur-unalias <custom-alias>` to remove the entry

### PopClip integration

1. Install [PopClip](https://pilotmoon.com/popclip/) and the [Alfred extension](https://pilotmoon.com/popclip/extensions/page/Alfred)
2. Configure [Fallback search](#fallback-search)

Combining with [Customized Trigger](#customized-trigger), you can achieve conversion without typing, like this

![PopClip integration](https://user-images.githubusercontent.com/23290356/218060033-8784ad46-e347-45c7-82aa-3de62fd83792.gif)
