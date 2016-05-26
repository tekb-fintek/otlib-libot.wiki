Indicators - Stochastic Oscillator
==================================

**Platform:** MetaTrader 4

# Availability

The Stochastic Oscillator (STO) is available as a feature of the
MetaQuotes MetaTrader 4 platform. The source code for the STO
indicator may be viewed in the MetaTrader 4 platform MetaEditor.

# Synopsis

The STO indicator is configured with three data parameters:
* K Period
* D Period
* Slowing Period

The STO indicator produces a graph comprised of a _Main_ chart line
and a _Signal_ chart line, both of which are displayed in the
indicator's data window. The data coordinates of the _Main_ chart line
are calculated as a percentage of:

1. Difference of market tick _close_ and _low_ rates (Numerator)
2. Difference of market tick _high_ and _low_ rates (Denominator)

The percentage is calculated individually, for each market tick to
which the indicator is applied.

The _Slowing Period_ parameter is applied in the calculation of the
data coordinates of the _Main_ chart line, such that the data
calculated immediately to the _Main_ chart line will follow the
actual market data by a number of market ticks equivalent to the
numeric value of the _Slowing Period_.

The data coordinates of the _Signal_ chart line are calculated as a
an average of data coordinates comprising the _Main_ chart
line, over duration `D`.

# An Interpretation

The STO indicator, in applications, _may_ serve to provide an
estimation of market rate reversal events. Frequently, when a market 
rate reversal _may be_ beginning, the STO indicator's _Main_ and
_Signal_ lines _may_ begin a trend of geometric convergence. Following
an actual market rate reversal, the STO indicator's _Main_ and
_Signal_ lines _may_ geometrically diverge. The geometric divergence
generally _may_ continue until the market rate trend has lost its
initial trading momentum - at which time, the indicator's _Main_ and 
_Signal_ lines may begin to geometrically converge, _possibly_ towards 
a subsequent market rate reversal.

Following a market rate reversal, the numeric magnitude of the
geometric divergence of the STO indicator _Main_ an _Signal_ lines
_may_ serve as to represent a quality of _strength of reversal_. 
During a geometrically acute trend, the STO indicator _Main_ and 
_Signal_ lines may diverge more distinctly than for a geometrically 
shallow trend, or in any duration of a characteristically _indecisive_
duration of market trading.

As a manner of a limitation for applications of the STO indicator:
When the indicator's _Main_ and _Signal_ lines have traversed into the
_upper percentile_ or _lower percentile_ of the chart's data area, the
strength of any subsequent market rate reversals may not be clearly
indicated in the chart. For any subsequent _indecisive_ market trading
in that duration, the signal produced of the indicator may seem
characteristically _ambiguous_ until the indicator's _Main_ and _Signal_
lines will have traversed into the _medium percentile_ of the
indicator's data area.

The indicator is, of course, not sufficient for producing a 100%
accurate estimation of future market rate trends. Combined in
an application with a small number of other indicators - such as the
Accumulation/Distribution indicator, the Commodity Channel Indicator,
and the Heikin Ashi indicator - the STO indicator itself may serve to
provide at least a meaningful characteristic for estimation about
immediate trends in the market rate.
