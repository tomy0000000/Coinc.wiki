<!-- MarkdownTOC -->

- [Overview](#overview)
- [Query](#query)
    - [Introduction](#introduction)
    - [Usage](#usage)
- [Copying Results](#copying-results)
- [Setting & Help Methods](#setting--help-methods)

<!-- /MarkdownTOC -->

## Overview

There are currently 4 methods to trigger Coinc's main conversion interface: 

* In Alfred, type the keyword `cur` along with the query (Recommended, supports hints and settings)
* In Alfred, type the keyword `coinc`, then press `⏎`
* In Alfred, type the query, then choose the fallback search (Setup required)
* With Hotkey, follow [this guide](https://github.com/tomy0000000/Coinc/wiki/Installation-&-Setup#setting-hotkey) to set it up

## Query

### Introduction

Query is compose of two arguments: 

* `[value]`: must be a decimal number, commas (`,`) will be ignored
* `[currency]`: can be either code (USD, JPY,...) or alias ($, ¥,...). For alias mapping, see [Currencies](../Currencies)

Queries are position-insensitive. Besides the `cur` keyword, arguments in the following methods can be typed in any order. Namely, the following queries all yield the same results:

* `cur 5 GBP CAD`
* `cur 5 CAD GBP`
* `cur GBP 5 CAD`
* `cur CAD 5 GBP`
* `cur GBP CAD 5`
* `cur CAD GBP 5`

### Usage

* `cur`: Convert between all favorite currencies and base currency with 1 unit based on `ORIENTATION` config

| `FROM_FAV`                                                   | `DEFAULT`                                                    | `TO_FAV`                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| <img width="613" alt="cur-FROM_FAV" src="https://user-images.githubusercontent.com/23290356/218050019-e1c899ac-3e6b-4c68-ba12-0e0abc006ff2.png"> | <img width="613" alt="cur-DEFAULT" src="https://user-images.githubusercontent.com/23290356/218050134-89fd840d-a0a4-4f26-af20-f18c03cc2c1e.png"> | <img width="613" alt="cur-TO_FAV" src="https://user-images.githubusercontent.com/23290356/218050147-50e24e6f-d2ba-4b3a-8ba4-95c4b625d074.png"> |

* `cur [value]`: Convert between all favorite currencies and base currency with [value] unit based on `ORIENTATION` config

| `FROM_FAV`                                                   | `DEFAULT`                                                    | `TO_FAV`                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| <img width="613" alt="cur 5-FROM_FAV" src="https://user-images.githubusercontent.com/23290356/218050292-ffebe523-557d-4d3a-bc76-8a263dfc47c9.png"> | <img width="613" alt="cur 5-DEFAULT" src="https://user-images.githubusercontent.com/23290356/218050313-8687e0bb-7c67-44f5-ab3d-e2fb20607bd4.png"> | <img width="613" alt="cur 5-TO_FAV" src="https://user-images.githubusercontent.com/23290356/218050325-793d578f-ff9f-4008-9ce1-645106d30513.png"> |





* `cur [currency]`: Convert between [currency] and base currency with 1 unit
  
  <img width="613" alt="cur TWD" src="https://user-images.githubusercontent.com/23290356/218050428-f06a97ba-1c65-456b-9fc8-6341e75d3af1.png">
* `cur [value] [currency]`: Convert between [currency] and base currency with [value] unit
  
  <img width="613" alt="cur 5 TWD" src="https://user-images.githubusercontent.com/23290356/218050472-d612f37c-921e-4779-8971-f96a79d87391.png">
* `cur [currency_1] [currency_2]`: Convert between [currency_1] and [currency_2] with 1 unit
  
  <img width="613" alt="cur TWD HKD" src="https://user-images.githubusercontent.com/23290356/218050561-b1b089d4-c410-4dc0-af97-83c471be0100.png">
* `cur [value] [currency_1] [currency_2]`: Convert between [currency_1] and [currency_2] with [value] unit
  
  <img width="613" alt="cur 5 TWD HKD" src="https://user-images.githubusercontent.com/23290356/218050570-1fc2018d-e9d6-4e2e-ba64-83ff2dbb72b9.png">

## Copying Results

* Press `⏎` or `⌘-C` on the converted item to copy the value
* Press `⌥-⏎` on converted item to copy value along correspond symbol

## Setting & Help Methods

* `cur-add`: Add a new currency to the favorite list
* `cur-rm`: Remove a currency from the favorite list
* `cur-arr`: Arrange orders of the favorite list
![cur-arr](https://user-images.githubusercontent.com/23290356/218050673-c21a1ecc-c541-46ea-a8ea-de473fe5bb4e.gif)
* `cur-ref`: Refresh Currency List & Rates (This happens automatically in the background, this is just a manual trigger)
* `cur-alias` and `cur-unalias`: Setting custom mapping between characters and currency, see [Customized Trigger](https://github.com/tomy0000000/Coinc/wiki/Installation-&-Setup#customized-trigger-alias) for details
* `cur-help`: Show a list of example usage or opens up this repository