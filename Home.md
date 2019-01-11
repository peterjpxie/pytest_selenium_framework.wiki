A Python pytest + selenium test framework example, which demonstrates the following:
* pytest test framework using test functions and classes.
* Selenium webdriver tests
* How to test a list of browsers for the same function (not copy & paste function/class)
* Page object model
* A few tricks
  * Take screenshots on exception, e.g., cannot find an element.
  * Implicit wait and explicit wait for loading pages or elements.

# Set up
1. Install Python3
2. Install required packages by pip3

`pip3 install -U pytest`

`pip3 install -U selenium`


# Run
Download the code, and run 'pytest' in the same folder.

`pytest`

Run with verbose details:

`pytest -v` 
