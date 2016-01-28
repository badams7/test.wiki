# Withdraw Cash

## Actor

* Customer

## Preconditions

## Postconditions

## Main Success Scenario
1. Customer presents card
2. System requests PIN
3. Customer enters PIN
4. System authenticates and presents menu
5. Customer selects withdraw option
6. System requests amount
7. Customers enters amount
8. System checks balance, debits account, and dispenses cash with optional receipt

## Extensions
2-8a. System idle for predetermined timeout period
  1. System requests if customer needs more time
  2. Customer requests additional time

     a. System idle for timeout period
       1. System ends session

  3. System resumes at previous screen

4a. Customer enters incorrect PIN:
  1. System indicates incorrect entry
  2. Resume at step 3

8a. Customer requests invalid amount of funds
  1. System indicates insufficient funds
  2. Resume at step 6