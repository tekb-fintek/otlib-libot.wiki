Mechanical Trading - MetaTrader 4, MQL4
=======================================

# Overview

* Autotrading
* Expert Advisors, Scripts, and Indicators
* Signal Subscriptions

# Function `OrderSend`

## Synopsis

* Limitations

    * `MODE_STOPLEVEL` - cf. `MarketInfo()`
    
    * Server-Side Limitations

* Order Properties

    * Buy, Sell [Limit/Stop] (`cmd`)

        * Selection of `cmd` value may be derived according to (both)

            1. Current Market Buy/Sell (Ask/Offer) Rates (`Pm`)

            2. Order Price (`Po`)

        * If `Pm ~ Po`, then no Limit/Stop

    * Price for Order

    * Volume of Order

    * Optional Properties

        * Slippage Value - generally analogous to Stop-Loss

        * Initial Stop-Loss Rate

        * Initial Take-Profit Rate

        * Expiration (datetime)

        * Comment (metadata, program specified)

        * _Magic Number_ (metadata, program specified)

* **Return Value:** _Ticket Number_ for initilized order, or `-1` on error

* **See also**

    * `OrderSelect`

    * `OrderCommission`

    * `OrderLots`

    * `OrderSwap`

    * `OrderModify`

    * `OrderClose`
