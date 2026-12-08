SQL Injection — Determine the Number of Columns

1. Lab Overview

- Category: SQL Injection
- Technique: UNION-Based SQL Injection
- Platform: PortSwigger Web Security Academy
- Difficulty: Apprentice
- Injection Point: Product category filter
- Tool: Burp Suite Community Edition
- Status: Completed

2. Objective

The objective of this lab was to determine how many columns the original SQL query returned.

I used UNION SELECT statements with NULL values to identify the correct number of columns required for a successful UNION query.

3. Understanding the Query

A simplified version of the application's SQL query looks like this:

SELECT name, description FROM products
WHERE category = 'Gifts';

A UNION attack combines the results of two SELECT statements.

For the UNION operation to work, both SELECT statements must return the same number of columns. The data types of corresponding columns must also be compatible.

4. Tools Used

- Burp Suite Community Edition
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

5. Testing Methodology

1. Opened the PortSwigger lab and accessed the shop website.
2. Selected a product category.
3. Captured the category request using Burp Suite.
4. Sent the request to Burp Suite Repeater.
5. Located the "category" parameter.
6. Modified the parameter using UNION SELECT statements.
7. Tested different numbers of NULL values.
8. Compared the responses to identify the correct column count.
9. Confirmed that the lab was solved.

6. Payload Used

I started testing with a UNION SELECT statement containing one NULL value:

' UNION SELECT NULL--

In the HTTP request, the payload was URL-encoded:

'+UNION+SELECT+NULL--

Payload Breakdown

- "'" closes the original SQL string.
- "UNION" combines the results of two SELECT statements.
- "SELECT" starts the second query.
- "NULL" provides a placeholder column value.
- "--" comments out the remaining part of the original query.

7. Additional Payload Examples

These examples demonstrate how to test different column counts.

Example 1 — One column

' UNION SELECT NULL--

Example 2 — Two columns

' UNION SELECT NULL,NULL--

Example 3 — Three columns

' UNION SELECT NULL,NULL,NULL--

Each additional NULL represents another column in the UNION SELECT statement.

The correct number of columns depends on the original SQL query.

8. Practical Observations

I used Burp Suite Repeater to modify the category parameter and test UNION SELECT statements.

NULL values were useful because they can be compatible with different SQL data types.

I compared the application responses while testing the column count. The lab accepted the test and was successfully solved.

9. Result

Status: Completed

I completed the PortSwigger lab by testing UNION SELECT statements and identifying the required column count.

10. Key Learning

- Understanding UNION-based SQL injection.
- Identifying the number of columns returned by a SQL query.
- Using NULL values during column-count testing.
- Understanding the requirements of UNION SELECT statements.
- Modifying HTTP requests with Burp Suite Repeater.
- Comparing application responses during SQL injection testing.

11. Security Impact

An attacker may use UNION-based SQL injection to retrieve information from other database tables.

If the vulnerable query exposes sensitive database information, this can lead to unauthorised data disclosure.

12. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL statements.
- Validate and safely handle user-controlled parameters.
- Apply least-privilege database permissions.
- Avoid exposing database errors and internal query details.

Practice Environment: PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.