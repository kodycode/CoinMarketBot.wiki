## CoinMarketCommands:
| Commands      | Arguments | Output        |
| ------------- | --------- | :------------:|
| $search or $s | **1.** Cryptocurrency to search for (i.e. bitcoin)<br>For multiple searches, seperate each coin with a comma (i.e. bitcoin,ethereum,litecoin)<br>**2.** (Optional) Currency to convert to (i.e. USD, EUR, etc.) | Displays the data of the specified currency. |
| $profit or $p | **1.** Cryptocurrency to search for (i.e. bitcoin)<br>**2.** Amount of crypto coins(i.e. 500)<br>**3.** Cost of each crypto coin that was bought at (i.e. 43.99)<br>**4.** (Optional) Currency to convert to (i.e. USD, EUR, etc.) | Determines how much profit you've made based on the cryptocurrency you specify, the amount of coins that was bought, and the price of each coin |
| $cc | **1.** Cryptocurrency to search for (i.e. bitcoin)<br>**2.** Amount of crypto coins(i.e. 500)<br>**3.** (Optional) Currency to convert to (i.e. USD, EUR, etc.) | Displays conversion results from an x amount of coins to fiat currency |
| $cf | **1.** Cryptocurrency to search for (i.e. bitcoin)<br>**2.** Amount of money to convert to coins(i.e. 99.99)<br>**3.** (Optional) Currency to convert to (i.e. USD, EUR, etc.) | Displays conversion results from fiat currency to an x amount of coins |
| $stats | (Optional) Currency to convert to (i.e. USD, EUR, etc.) | Displays the overall stats of the coin market |
| $help | | Displays available commands and descriptions of them |

## MiscCommands:
| Commands      | Arguments | Output        |
| ------------- | --------- | :------------:|
| $profile | | Shows profile page |
| $contact | | Shows contact information |
| $donate | | Shows donation information |

## SubscriberCommands:
In place of the live command, we have a new subscriber feature. You can subscribe to the bot's subscriber list with ```$sub```, and from there you can add currencies to receive live posts from using ```$addc [enter cryptocurrency here]```. You can also toggle if you want the bot to purge messages or not (by default it will not purge the messages) by typing ```$purge```. To remove a currency you do not want to subscribe from, simply type ```$remc [cryptocurrency here]```. To unsub from the channel, just type ```$unsub```.

The bot will post an update every 5 minutes, since the coinmarketcap data is updated every 5 minutes.

| Commands      | Arguments | Output        |
| ------------- | --------- | :------------:|
| $sub | **1.** (Optional) Currency to convert to (i.e. USD, EUR, etc.) | Subscribes the current channel to live updates |
| $unsub | | Unsubscribes the channel from live updates |
| $purge | | Toggles whether you want the bot to purge messages in the server or not (removes 10 msgs every iteration) |
| $addc | **1.** Cryptocurrency to get live updates of | Adds a cryptocurrency to get live updates of |
| $remc | **1.** Cryptocurrency to remove from getting live updates of| Removes a cryptocurrency from getting live updates of |

If no fiat currency is entered, the command will default to display in USD.

***Currencies supported:***

USD, AUD, BRL, CAD, CHF, CLP, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PKR, PLN, RUB, SEK, SGD, THB, TRY, TWD, ZAR

**Currently, fiat conversions are handled by a 3rd party library to simplify the amount of requests needed. It may not be as exact as what coinmarketcap says on their website, but it should be accurate.**

Stay tuned for more features.
