SQL Injection — Retrieve Multiple Values in a Single Column

1. Lab Overview

- Category: SQL Injection
- Technique: UNION-Based SQL Injection
- Platform: PortSwigger Web Security Academy
- Difficulty: Practitioner
- Injection Point: Product category filter
- Tool: Burp Suite Community Edition
- Status: In Progress

2. Objective

The objective of this lab is to retrieve multiple pieces of information from a database when the application displays only one suitable text column.

The technique uses SQL concatenation to combine multiple values into a single returned column.

3. Understanding the Technique

Sometimes a UNION-based SQL injection allows only one column to display text.

Instead of retrieving separate values in separate columns, SQL concatenation can combine them into one string.

For example, two database fields can be combined into a single result:

SELECT username || ':' || password FROM users;

The exact concatenation syntax depends on the database management system.

4. Tools Used

- Burp Suite Community Edition
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

5. Testing Methodology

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

6. Example Payloads

The following examples demonstrate concatenation in a PostgreSQL-style database.

Example 1 — Combine username and password:

username || ':' || password

Example 2 — Combine two text values:

'admin' || ':' || 'test'

Example 3 — Use concatenation in a UNION query:

' UNION SELECT username || ':' || password FROM users--

These examples assume a compatible one-column UNION position. The actual payload must match the original query's column count and database syntax.

7. Practical Observations

- Concatenation can combine multiple values into one text result.
- A separator such as ":" makes the returned values easier to distinguish.
- Database systems may use different concatenation operators or functions.
- The number of returned columns must still match the original query.
- Burp Suite Repeater helps compare responses during testing.

8. Result

Status: In Progress

The practical result will be updated after completing the PortSwigger exercise.

9. Key Learning

- Combining multiple database values into one result.
- Understanding SQL string concatenation.
- Using separators to distinguish returned values.
- Applying concatenation in UNION-based SQL injection.
- Understanding database-specific SQL syntax.

10. Security Impact

An SQL injection vulnerability may allow an attacker to retrieve multiple sensitive database values through a single displayed column.

This can expose account information and other data that should remain protected.

11. Security Recommendations

- Use parameterized queries and prepared statements.
- Avoid building SQL queries through string concatenation of user input.
- Apply least-privilege database permissions.
- Protect sensitive database information.
- Avoid exposing query results that are not required by the application.

Practice Environment: PortSwigger Web Security Academy.

All testing should be performed only in authorised training environments.