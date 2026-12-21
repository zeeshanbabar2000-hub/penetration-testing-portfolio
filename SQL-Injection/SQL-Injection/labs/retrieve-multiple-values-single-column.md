SQL Injection — Retrieve Multiple Values in a Single Column

1. Lab Overview

Category: SQL Injection
Technique: UNION-Based SQL Injection
Platform: PortSwigger Web Security Academy
Difficulty: Practitioner
Injection Point: Product category filter
Tools: Burp Suite Community Edition, Repeater, Web Browser
Status: Completed

2. Objective

The objective of this lab was to retrieve multiple pieces of information from a database when the application displays only one suitable text column.

I used SQL concatenation to combine multiple values into a single returned column.

3. Understanding the Technique

Sometimes a UNION-based SQL injection allows only one column to display text.

Instead of retrieving separate values in separate columns, SQL concatenation can combine multiple values into one string.

For example, two database fields can be combined into a single result:

SELECT username || ':' || password FROM users;

The exact concatenation syntax depends on the database management system.

4. Testing Methodology

1. Opened the PortSwigger lab.
2. Selected a product category.
3. Captured the category request using Burp Suite.
4. Sent the request to Burp Suite Repeater.
5. Reviewed the vulnerable category parameter.
6. Identified the number of columns returned by the original query.
7. Identified a column that accepts text.
8. Tested a concatenation expression to combine multiple values.
9. Reviewed the application response.
10. Used the returned information to complete the lab.

5. Payloads Used

The lab uses Oracle database syntax. Oracle uses "||" for string concatenation.

Example 1 — Test a text-compatible column:

' UNION SELECT NULL,'abc'--

Example 2 — Combine username and password:

' UNION SELECT NULL,username || '~' || password FROM users--

The second payload combines the username and password using "~" as a separator.

6. Practical Observations

- Concatenation can combine multiple values into one text result.
- A separator such as "~" makes the returned values easier to distinguish.
- Database systems may use different concatenation operators or functions.
- The number of returned columns must still match the original query.
- Burp Suite Repeater helps compare responses during testing.

7. Result

The lab was successfully completed by retrieving multiple database values through a single text-compatible column.

Status: Completed

8. Key Learning

- Combining multiple database values into one result.
- Understanding SQL string concatenation.
- Using separators to distinguish returned values.
- Applying concatenation in UNION-based SQL injection.
- Understanding database-specific SQL syntax.

9. Security Impact

An SQL injection vulnerability may allow an attacker to retrieve multiple sensitive database values through a single displayed column.

This can expose account information and other data that should remain protected.

10. Security Recommendations

- Use parameterized queries and prepared statements.
- Avoid building SQL queries through string concatenation of user input.
- Apply least-privilege database permissions.
- Protect sensitive database information.
- Avoid exposing query results that are not required by the application.

Practice Environment: PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.