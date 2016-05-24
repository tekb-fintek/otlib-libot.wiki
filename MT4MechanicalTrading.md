Mechanical Trading - MetaTrader 4, MQL4
=======================================

# Overview

* Autotrading
    * Platform Permissions
    * Event Sources
        * Expert Advisors, Scripts, and Indicators
            * See Also: [MT4Programming][MT4Programming]
        * Signal Subscriptions

# Function `OrderSend`

## Synopsis

* Limitations

    * `MODE_STOPLEVEL` - cf. `MarketInfo()`
    
    * Server-Side Limitations

* Order Properties

    * Buy, Sell and Limit/Stop (`cmd`)

        * Selection of `cmd` value may be derived according to (both)

            1. Current Market Buy/Sell (Ask/Offer) Rates (`Pm`)

            2. Order Price (`Po`)

            3. Requesetd Buy/Sell Action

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

* **Return Value:** _Ticket Number_ for open order, or `-1` on error

* **See also**

    * `OrderSelect`

    * `OrderCommission`

    * `OrderLots`

    * `OrderSwap`

    * `OrderModify`

    * `OrderClose`


[MT4Programming]: ./MT4Programming.md "Programming - MetaTrader 4"
