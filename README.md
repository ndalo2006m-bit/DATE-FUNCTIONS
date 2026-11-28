

# SQL Date Functions

## Project Overview

This repository contains practical SQL exercises focused on working with dates and applying date functions to business-related datasets.

The exercises explore how dates can be extracted, formatted, compared and calculated to organise time-based information. Using sample data from orders, transactions, deliveries, bookings and customer records, the queries demonstrate how date functions can help answer questions about business activities over time.

## Objectives

- Understand how SQL date functions work.
- Extract specific information such as days, months, years and quarters from dates.
- Convert and format date values for easier interpretation.
- Calculate the number of days between dates.
- Identify time periods and organise records according to dates.
- Apply date functions to practical business scenarios.

## SQL Concepts Covered

| Function | Purpose |
|---|---|
| `DAY()` | Extracts the day of the month. |
| `DAYNAME()` | Returns the name of the weekday. |
| `MONTH()` | Extracts the month from a date. |
| `YEAR()` | Extracts the year from a date. |
| `QUARTER()` | Identifies the quarter of the year. |
| `CURRENT_DATE()` | Returns the current date. |
| `TO_DATE()` | Converts a value into a date. |
| `TO_CHAR()` | Formats a date into a specified representation. |
| `DATEDIFF()` | Calculates the difference between two dates. |
| `DATEADD()` | Adds a specified time interval to a date. |
| `LAST_DAY()` | Returns the final day of a month. |
| `DATE_TRUNC()` | Truncates a date to a specified time unit. |

## Practical Applications

The exercises apply date functions to different business situations, including:

- **Order and transaction tracking:** Extracting years, months and quarters to organise business records by time period.
- **Delivery scheduling:** Calculating expected delivery dates using existing order dates.
- **Customer activity:** Measuring the number of days since a customer's last purchase.
- **Subscription and booking management:** Identifying month-end dates and extracting relevant booking information.
- **Customer recency:** Using the time since a customer's last purchase to classify customers as active, at risk or inactive.
- **Time-based filtering:** Identifying orders and transactions that fall within particular periods.

## Tools Used

- SQL
- Databricks

## Conclusion

This project demonstrates how SQL date functions can be used to transform date information into meaningful business insights. By extracting date components, calculating time differences and organising records into relevant periods, the exercises show how businesses can monitor transactions, manage schedules and better understand customer activity over time.
