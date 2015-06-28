# Functional

* The path to a valid configuration file
* The following fields must be defined in the configuration file: PORTFOLIO.tickers, STRATEGY.name, STRATEGY.indicators. All other variables will have default values.
* Any subsequent same-named config setting overwrites the previous value.
* A sample period, defined by the start_date and end_date, where start_date < end_date and the dates are in the format yyyymmdd
* System must have either gzip or zip compression utilities if compress_output config option is selected
* Approx. 4MB of RAM
* Approx. 4MB HD space
* Approx. 3MB of uncompressed HD space per ticker symbol if cache config option is turned on
* Data feed must provide corporate-action adjusted prices (Adj.Close column from Yahoo Finance)
* Data feed must provide ability to generate trade-date calendar.
* Indicator Library must be robust
* Indicators must be able to calculate simple statistics such as count, mean, and standard deviation
* Indicators methods must return Boolean value
* Multiple indicators can be chained together with AND logic.
* DataManger must know and validate (per ticker) the boundaries of the sample period, mark-out periods, and maximum indicator lookback period.
* TradeManger must ignore events in overlapping mark-out periods to ensure independent events.
* A trade log must be produced
* The final report must be easily read by human and machine

# Non-Functional

* lightweight
* use on any OS that has python installed
* easily reproduce the back-tests (experiments) will configs
* independent instantiations of the application (i.e. if we run the program multiple times at the same time, we won't have errors)

