Programming - MetaTrader 4
==========================

**Platform:** MetaTrader 4

# MetaTrader 4 Program Kinds

* Script
* Indicator
* Expert Adviser (EA)

**Documentation**

* [Program Running][running] - MQL4 Reference

# Program Structure

* **Buffers**
    * `ArraySetAsSeries`
    * `IndicatorBuffers`
    * `SetIndexBuffer`
* **Events**
    * Script Events: `OnInit`, `OnStart`, `OnDeinit`
    * Indicator Events: `OnInit`, `OnCalculate`, `OnTimer`, `OnChartEvent`, `OnDeinit`
    * Expert Adviser Events: `OnInit`, `OnTick`, `OnTimer`, `OnChartEvent`, `OnTester`, `OnDeinit`
    * Further Information
        * [Program Running][running] - MQL4 Reference
        * [Client Terminal Events][event_fire] - MQL4 Reference
        * [Event Handling Functions][events] - MQL4 Reference
* **Visuals**
    * Chart Objects
    * Indicator Lines
* **Interactive Elements**
    * Expert Configuration Wizard
        * EA Description
        * Interactive Configuration of Program Input Parameters
        * EA Permissions
    * Order Mangagement
    * External GUI Toolkits (DLL)
    * Strategy Tester
* **Complex Platform/Program Elements**
    * Timers
        * Further Information
            * [Event Handling Functions][events] - MQL4 Reference
            * [`EventSetTimer`][eventsettimer] - MQL4 Referece
            * [Event Functions][event_fire] - MQL4 Reference
    * Orders
    * Accounting
    * Signals and Subscriptions
    * File Resources
    * HTTP Resources

# Program Execution

* Events
* `IsStopped`
* `ExpertRemove`
* Errors
    * Error Kinds
    * Logging and Reporting
* Permissions

# MQL4 Project Kinds

**Context:** MQL Wizard (`File -> New` Menu Item)

* Expert Advisor
* Custom Indicator
* Script
* Library
* Include File
* Class Definition

# Component-Oriented Development

## General Concepts - Component-Oriented Development

* Component Source Code Availability
* Component Distribution
* Component Installation
* On-Site Issue Tracking
* Component Updates

## Component-Oriented Development with MetaTrader 4

### Interactive Tools

* MetaEditor
* Strategy Tester
* MetaTrader 4 Platform GUI (Desktop Platforms)

### Automated Tools

* MQL4 Compiler

### VPS Tools

(TBD)

# MQL4 Similarity to C++

(TBD)

# Other Trading Platforms

(TBD)

[running]: https://docs.mql4.com/runtime/running "Program Running - MQL4 Reference"
[events]: https://docs.mql4.com/basis/function/events "Event Handling Functions - MQL4 Reference"
[eventfunctions]: https://docs.mql4.com/eventfunctions "Event Functions - MQL4 Reference"
[event_fire]: Client Terminal Events "Client Terminal Events - MQL4 Reference"
[eventsetttimer]: https://docs.mql4.com/eventfunctions/eventsettimer "EventSetTimer - MQL4 Referece"
