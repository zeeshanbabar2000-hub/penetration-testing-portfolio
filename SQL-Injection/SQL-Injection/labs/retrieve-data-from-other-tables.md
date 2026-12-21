SQL Injection — Retrieve Data from Other Tables

1. Lab Overview

Category: SQL Injection
Technique: UNION-Based SQL Injection
Platform: PortSwigger Web Security Academy
Difficulty: Practitioner
Injection Point: Product category filter
Tools: Burp Suite Community Edition, Repeater, Web Browser
Status: Completed

2. Objective

The objective was to use a UNION-based SQL injection vulnerability to retrieve information from a different database table.

In this lab, the target table was "users". It contained usernames and passwords, including the administrator account.

3. Understanding the Technique

A UNION attack allows an injected SQL query to combine results from the original query with results from another SELECT statement.

For this to work:

- Both SELECT statements must return the same number of columns.
- Corresponding columns must have compatible data types.
- The application must display the returned results.

In the previous labs, I practised identifying the number of columns and finding a column that accepts text.

This lab applies those techniques to retrieve data from another table.

4. Testing Methodology

1. Opened the PortSwigger lab.
2. Selected a product category.
3. Captured the category request using Burp Suite.
4. Sent the request to Burp Suite Repeater.
5. Reviewed the vulnerable category parameter.
6. Used the column count identified in the previous exercise.
7. Tested a UNION SELECT statement against the "users" table.
8. Retrieved the username and password fields.
9. Reviewed the response to identify the returned account information.
10. Used the lab's intended login process to verify the administrator account.

5. Payloads Used

The following payload assumes the original query returns two columns and both positions accept text.

Retrieve usernames and passwords:

' UNION SELECT username,password FROM users--

URL-encoded version:

%27%20UNION%20SELECT%20username%2Cpassword%20FROM%20users--

The query selects the "username" and "password" columns from the "users" table.

6. Additional Payload Examples

These examples demonstrate the same technique in the authorised training environment.

Example 1 — Retrieve usernames:

' UNION SELECT username,NULL FROM users--

Example 2 — Retrieve passwords:

' UNION SELECT NULL,password FROM users--

These examples assume a two-column query. The selected columns must match the original query's column count and data types.

7. Practical Observations

- The UNION statement can retrieve information from a different table.
- The table and column names must be known or discovered.
- Column count and data-type compatibility are important.
- Burp Suite Repeater makes it easier to modify requests and compare responses.
- Application responses can reveal information that was not intended to be publicly accessible.

8. Result

The lab was successfully completed by retrieving account information from the "users" table and verifying the administrator account through the intended login process.

Status: Completed

9. Key Learning

- Using UNION-based SQL injection to access another table.
- Selecting specific database columns.
- Understanding table and column names.
- Applying column-count and data-type checks.
- Analysing application responses with Burp Suite Repeater.

10. Security Impact

An SQL injection vulnerability may allow an attacker to access information stored in database tables beyond the application's intended query.

Depending on database permissions, exposed information may include usernames, password hashes, personal information, or other sensitive records.

11. Security Recommendations

- Use parameterized queries and prepared statements.
- Never construct SQL queries by directly concatenating user input.
- Apply least-privilege permissions to database accounts.
- Avoid exposing database errors and sensitive query results.
- Store passwords using secure password-hashing algorithms.

Practice Environment: PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.