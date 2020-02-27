## Conversion

There are currently 4 ways to trigger Coon's main conversion interface:

| Method                                                       | Showing other helping method | Demo |
| ------------------------------------------------------------ | ---------------------------- | ---- |
| In Alfred, type the keyword `cur` along with query           | ✅                            |      |
| In Alfred, type the keyword `coon` then press `⏎`            | ❌                            |      |
| In Alfred, type the query then choose the fallback search (Setup required) | ❌                            |      |
| Press the Hotkey (Default is `⌥-C`, but you can change it)   | ❌                            |      |

## Query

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

The following examples demonstrate using the default config and settings

| Query                                   | Results                                                      | Demo |
| --------------------------------------- | ------------------------------------------------------------ | ---- |
| `cur` (`ORIENTATION`)                   | `ORIENTATION` = `DEFAULT`:<br />1 <favs> = ? <base><br/>1 <base> = ? <favs><br/>`ORIENTATION` = `FROM_FAV`<br />1 <favs> = ? <base><br />`ORIENTATION` = `TO_FAV`<br />1 <base> = ? <favs> |      |
| `cur [value]`                           |                                                              |      |
| `cur [currency]`                        | 1 `[currency]` = ? `[base]`<br/>1 `[base]` = ? `[currency]`  |      |
| `cur [value] [currency]`                | `[value] ` `[currency]` = ? `[base]`<br/>`[value]` `[base]` = ? `[currency]` |      |
| `cur [currency_1] [currency_2]`         | 1 `[currency_1]` = ? `[currency_2]`<br/>1 `[currency_2]` = ? `[currency_1]` |      |
| `cur [value] [currency_1] [currency_2]` | `[value] ` `[currency_1]` = ? `[currency_2]`<br/>`[value] ` `[currency_2]` = ? `[currency_1]` |      |

