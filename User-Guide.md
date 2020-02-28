<!-- MarkdownTOC -->

- [Conversion Method](#conversion-method)
- [Query](#query)
- [Setting & Help Methods](#setting--help-methods)

<!-- /MarkdownTOC -->

## Conversion Method

There are currently 4 methods to trigger Coon's main conversion interface, only the first method gives you hint for setting and help method along with other alfred results

| Method                                                                     | Demo |
| -------------------------------------------------------------------------- | ---- |
| In Alfred, type the keyword `cur` along with query                         |      |
| In Alfred, type the keyword `coon` then press `⏎`                          |      |
| In Alfred, type the query then choose the fallback search (Setup required) |      |
| Press the Hotkey (Default is `⌥-C`, but you can change it)                 |      |

## Query

### Introduction

Query is compose of two arguments

* `[value]`: must be a decimal number, commas (`,`) will be ignored
* `[currency]`: can be either code (USD, JPY,...) or alias ($, ¥,...), for alias mapping, see [Currencies](./Currencies.md)

Query is position-insensitive, besides the `cur` keyword, arguments in the following methods can be typed in any order. Namely, the following query all yields the same results:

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
| ![cur-FROM_FAV](https://github.com/tomy0000000/Coon/blob/master/assets/cur-FROM_FAV.png) | ![cur-DEFAULT](https://github.com/tomy0000000/Coon/blob/master/assets/cur-DEFAULT.png) | ![cur-TO_FAV](https://github.com/tomy0000000/Coon/blob/master/assets/cur-TO_FAV.png) |

* `cur [value]`: Convert between all favorite currencies and base currency with [value] unit based on `ORIENTATION` config

| `FROM_FAV`                                                   | `DEFAULT`                                                    | `TO_FAV`                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![cur 5-FROM_FAV](https://github.com/tomy0000000/Coon/blob/master/assets/cur%205-FROM_FAV.png) | ![cur 5-DEFAULT](https://github.com/tomy0000000/Coon/blob/master/assets/cur%205-DEFAULT.png) | ![cur 5-TO_FAV](https://github.com/tomy0000000/Coon/blob/master/assets/cur%205-TO_FAV.png) |

* `cur [currency]`: Convert between [currency] and base currency with 1 unit
  ![cur TWD](https://github.com/tomy0000000/Coon/blob/master/assets/cur%20TWD.png)
* `cur [value] [currency]`: Convert between [currency] and base currency with [value] unit
  ![cur 5 TWD](https://github.com/tomy0000000/Coon/blob/master/assets/cur%205%20TWD.png)
* `cur [currency_1] [currency_2]`: Convert between [currency_1] and [currency_2] with 1 unit
  ![cur TWD HKD](https://github.com/tomy0000000/Coon/blob/master/assets/cur%20TWD%20HKD.png)
* `cur [value] [currency_1] [currency_2]`: Convert between [currency_1] and [currency_2] with [value] unit
  ![cur 5 TWD HKD](https://github.com/tomy0000000/Coon/blob/master/assets/cur%205%20TWD%20HKD.png)

## Copying Results

* Press `⏎` or `⌘-C` on converted item to copy value
* Press `⌥-⏎` on converted item to copy value along correspond symbol

## Setting & Help Methods

* `cur-add`: Add a new currency to favorite list
* `cur-rm`: Remove a currency from favorite list
* `cur-arr`: Arrange orders of the favorite list
![cur-arr](https://github.com/tomy0000000/Coon/blob/master/assets/cur-arr.gif)
* `cur-ref`: Refresh Currency List & Rates
* `cur-help`: Show a list of example usage or opens up this repository