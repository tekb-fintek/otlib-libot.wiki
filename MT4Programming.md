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
        * Accessible to platform user, via
          `Charts -> Objects -> Object List` menu item
        * A diverse range of chart object types are avaialble for
          applications in technical analysis, in the MetaTrader
          platforms
    * Indicator Lines
        * Drawn by MQL programs defined and installed as applicaions
          of an _Indicator_ program kind
        * Initialization
            * `IndicatorShortName`
            * `SetIndexBuffer`
            * `SetIndexLabel`
            * `SetIndexStyle`
                * Shape Styles: Line, Secion, Histogram, Arrow,
                  Zigazag, None
                * Line Styles: Solid, Dash, Dot, Dash-Dot, Dash-Dot-Dot
            * `SetIndexDrawBegin`
        * Update
            * Proceediing from `SetIndexDrawBegin`, indicator lines
              **_may be_ (?)** updated automatically by the MetaTrader
              4 platform, consequent with appending of additional
              buffer data to the respectivd _Index Buffer_
            * TBD: Differeniate _data buffers_ and _drawn buffers_, cf
              `SetIndexDrawBegin` (?)
            * TBD: Determine how _drawn buffers_ are matched to
              individual _chart ticks_ for indicator line drawing
              functions of differing _shape styles_ (e.g
              `DRAW_SECTION`, `DRAW_LINE`, etc)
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
* Library (`library` property set)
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

## Similariies

* Preprocessor Definitions
* Type System
    * Primitive Types
    * Struct Types
    * Class Definitions
* Functional Syntax and Semantics
* Definition Visibility
* ...

## Differences

* Namespaces
* Function import/export semantics
    * MQL4 allows for a rudimentary manner of code reuse, however the
      semantics of it in application are not all too clear.
    * MQL4 Early Binding
    * MQL4 limitations on parameter types for functions reused via `#import`
    * Exporting/Importing Class Definitions in MQL4 not known to be
      possible.  If class definitions can be reused via `#import` in MQL4,
      the syntax for such reuse is not described in the documentation
* "Constant variable cannot be passed as reference" - Error message
  produced by the MQL4 compiler, for a call to a function imported
  from an MQL4 library. The function declares 'const' for some array
  type parameters passed as arguments to the function.
* Exporting/Importing functions with default parameters e.g `bool
  foo=true`? Not known to be possible
* ...

# Other Trading Platforms

(TBD)

[running]: https://docs.mql4.com/runtime/running "Program Running - MQL4 Reference"
[events]: https://docs.mql4.com/basis/function/events "Event Handling Functions - MQL4 Reference"
[eventfunctions]: https://docs.mql4.com/eventfunctions "Event Functions - MQL4 Reference"
[event_fire]: Client Terminal Events "Client Terminal Events - MQL4 Reference"
[eventsetttimer]: https://docs.mql4.com/eventfunctions/eventsettimer "EventSetTimer - MQL4 Referece"
