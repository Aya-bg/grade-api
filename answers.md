Q1:

test_coefficients_are_used: checks that grades are multiplied by their coefficients and rounded to two decimals.

test_invalid_values_are_rejected: checks that invalid grades like negative numbers, values over 20, strings or None raise a ValueError

if >= was changed to > in module_status, test_pass_mark_is_inclusive would fail because a grade of 10 would be marked as "not validated" 

Q2:

without quotes, YAML treats 3.10 as a decimal number and drops the trailing zero turning it to 3.1. 

GitHub actions would then fail trying to install Python 3.1 instead of Python 3.10 

Q3:

test_average_endpoint and test_coefficients_are_used both failed with an AssertionError cuz the Api returned 12 instead of 12.33 (round() without ", 2" rounded to a whole number)

if this went to production without tets, users would recieve inaccurate whole number averages instead of exact two decimal grades, and borderline averages like rounding 9.6 to 10 could get the wrong validation status


