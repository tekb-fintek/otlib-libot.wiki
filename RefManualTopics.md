OTLIB Reference Manual
======================

# OTLIB Applications Reference

## Introduction

### Structure of the OTLIB Reference Manual

* **Reference Concepts**
* **Application Concepts**
* **Project Developer Documentation**
    * Ed. Note: cf. Project structure at GitHub
    * Ed. Note: cf. Platforms & Toolchain Availability

----

### Developing the OTLIB Reference Manual

(Ed. Note - Context: Project Developer Documentation)

* **Wiki**
    * On-the-fly _content development_
    * Limited Availability
* **Darwin Information Typing Architecture** (**DITA**)
    * Formalized Content Development
        * Topical Content Models (Ed. Note: cf. `topic` and typically derived elements)
        * Topical Organization Schemes (Ed. Note: cf. `ditamap` and typically derived elements)
        * **Publishing with DITA-OT**
            * DITA-OT Availability
            * Extension Modules
                * DITA4Publishers
                * DITA-NG (Ed. Note: RELAX NG Schema format; Emacs Lisp - Application Components - nXML)
            * Developing Custom Extensions for DITA-OT
                * DITA Platform Concepts
                    * Domains (Ed. Note: ... and Schema Vocabularies)
                    * Shells (Ed. Note: Component-oriented _content development_ with DITA)
                    * ... 
                    * Ed. Note: xref DITA 1.2
                * Ant
                    * Ant build file format
                    * Plugins for Ant
                    * Tool Orchestration with Ant
                    * Ed. Note: Java(R)
                * Schema Formats (DITA XSD, DITA DTD, non-canonical RNG XML and RELAX NG Compact schema formats for DITA schema; schematron)
                * **XSLT** (Ed. Note: Application - DITA-OT and extensions)
                    * XML Schema Datatypes
                    * XSLT Format
                    * XPath and XQuery Expressions
                    * XSL Transform Engines
                        * ...
                        * Saxon, Saxon-HE, ...
                    * XSL-FO
                        * Concepts ..
                        * Tools ...
                            * Apache FOP ...
                * Shell Utilities
                    * Gnuplot
                    * TeX Utilities
                    * ...
                * Desktop Applications - Media Editing Platforms
                    * Inkscape
                    * GNU Image Manipulation Program (GIMP)
                    * Audacity
                    * ...
                    * Ed. Note: Multimedia integration for DITA
                * Desktop Applications - Bibliography Platforms
                    * jabRef
                    * Zotero
                    * ...
                    * Ed. Note: Bibliography source formats; Bibliography publication formats/styles; DITA-OT and extensions
    * **Publishing to Multiple Formats** (HTML, PDF, EPUB, ...)
        * Authorship
        * Formatting (Ed. Note: cf. DITA-OT, DITA4Publishers, ...)
        * Editorial Processes
        * Publication - Processes - Media Distribution
        * Social Networking and Media Availability


----

## Primary Topics

(Ed. Note - Context: Reference Concepts, Application Concepts)

* Market Telemetry and Data Analysis
* Order Placement
* Utility Scripts

## Bluesky Topics

(Ed. Note - Context: Project Developer Documentation - OTLIB Design and Applications)

* Platform Interaction (HCI)
* Platform Messaging (cf. MQL5)
* Network Interoperability (cf. MQL5 VPS hosting options, see also: LAN/WAN Architectures - Concepts and Applications)

# Misc. Topics - _Application Development_

## Buffering Stochastic Time-Series Data

(Ed. Note - Context: Application Concepts)

* cf. _Stack model_ for _non-platform-managed_ buffers
* Concept: _Platform-Managed Buffers_ (Platforms: MQL, MT4, MT5)

## Time Data Interchange

(Ed. Note - Context: Application Concepts)

* Local Time
* Market Time
* GMT

## Macroeconomics

(Ed. Note - Context: Reference Concepts)

* Market TA and Social Theory
* News, Policies, and Opinions
* Translation to Microeconomic Transactions

## Microeconomics

(Ed. Note - Context: Reference Concepts)

* Statistical Models
    * Trivial Supply/Demand Models 
    * ...
* Applications
    * Bureaucratic Governance
    * ...

## Logic, Mathematics, and System Dynamics

(Ed. Note - Context: Reference Concepts)

* Partially-Observable Systems
* Nondeterministic Systems
* Nonlinear Functions and Initial States
* Algebraic Models
* Geometric Models
* Statistical Models and Affine Spaces

## Fundamental Concepts of Binary Options Trade

(Ed. Note - Context: Reference Concepts)

* Canonical Lexicons
* Localized Translations
* Regional Availability of Select Markets (Ed. Note: CFDs, ...)

### Fundamental Concepts of Forex Trade

(Ed. Note - Context: Reference Concepts)

* Currency Pairs
    * Base Currency, Counter Currency, and Swap Models
    * Translation to Points Scale
    * OHLC Ticks and Realtime Data Evolution
* Buy/Sell Logistics
    * Buy/Sell Market, Buy/Sell Limit, Buy/Sell Stop
    * Market Stoplevel
    * Risk Mitigation - Stop Loss (SL) and Take Profit (TP) Rates (Ed. Note: Static rates)
* Networking with the Brokerage - Forex
    * Broker Networks - Forex
        * ... (Ed. Note: Forex, non-ECN, and not VPS)
        * ECN (Ed. Note: Data concurrency)
        * VPS (Ed. Note: MetaTrader platforms)
    * Financial Services Networks (Ed. Note: Fintech; Bitcoin and other Cryptocurrencies; Financial Logistics at Scale)
    * Markets and Timescales
* Portfolio Management
    * Equity, Margin, and Leverage
    * Order Management
    * Strategies and Estimates
    * Paper Trading
* Technical Analysis
    * Timeframe Periods (Ed. Note: cf. stochastic data sampling rates)
    * Charting Methods
        * Candlesticks
            * OHLC Candlesticks
            * Heikin Ashi Candlesticks
        * Linear Graphs
        * Multi-Linear Graphs
        * Relativistic Graphs (Ed. Note: cf. HADiff Indciator, OTLIB)
        * ...
* Mechanical Trading - Forex
    * Risks
    * Risk-Limiting Factors
    * Competitions
    * Incentives
