**Author Kelly, Justin**

**Date 2015-06-21**

# Test Plan and Results

As this program will have many moving parts, it has been parsed into six separate classes.  These classes will execute the program, fetch data, compile results, and output the results as requested. The program’s development shall be tested piece meal as time continues.  

## Test Case 1:

This test case was simply to ensure that the runBacktester.py file is properly accepting input from the user and storing it properly.  While not testable, some classes were imported and classed, although those classes are still being developed. **Expectations**: It is expected that the runBacktest.py file will execute without fail. The user will input his queried data and the program will confirm his entries. **Results**: The test was without flaw and the file was storing user input properly.

## Test Case 2:

During test case two, we shall ensure that the program is capable of compiling without error and outputting an actual data file without actually calculating statistics from data, or pulling data. This test case will ensure the Config Class is configured properly and correctly parsing the command line arguments.  The TradeManager Class, and a logger will be incorporated into this test. **Expectations**: It will be imperative that the config class executes without flaw.  It is expected that ensure the TradeManager class to execute without flaw may take time. The program should compile without error. **Results**: TBD

## Test Case 3:

This test case will simply begin to pull data from the source and ensure that it is pulling properly.  Output will be bypassed and the data of the pull will be simply saved to a txt file. **Expectation**: Ensuring that data is being pulled properly is not expected to be difficult. The data should match exactly as it was pulled. **Results**: TBD

## Test Case 4:

Test case 4 will test against the indicators and the class used to run them. Indicators will be tested and ran against the data by the TradeManager Class. Data markers, which meet the indicators, will be printed to a .txt file and compared against an expected output. **Expectations**:  Either test case 4 or 5 will prove the most difficult.  Two very complex classes will be integrated and it is possible that it will take much decoding to get them to run properly. The noted indicators should match what is expected **Results**: TBD

## Test Case 5:

Test case 5 shall test against the analysis class and bring everything together. Results will be compared against a comparable program to ensure data integrity.  We shall then output the format into a readable format. **Expectation**: As noted previously, this is expected to be one of the hardest test cases.  The mathematics involved in creating statistics and outputs will not be easy.  It may take time to resolve errors. The program should compile comparable statistics to open source programs. **Results**: TBD

