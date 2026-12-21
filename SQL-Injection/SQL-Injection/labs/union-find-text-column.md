SQL Injection — Find a Column Containing Text

1. Lab Overview

Category: SQL Injection
Technique: UNION-Based SQL Injection
Platform: PortSwigger Web Security Academy
Difficulty: Apprentice
Injection Point: Product category filter
Tools: Burp Suite Community Edition, Repeater, Web Browser
Status: Completed

2. Objective

The objective of this lab was to identify which column in the original SQL query could accept text data.

The lab provided a random string that I needed to retrieve through a UNION-based SQL injection.

3. Understanding the Technique

A UNION-based SQL injection requires both SELECT statements to return the same number of columns.

The original query in this lab returns three columns.

After confirming the column count, I tested each column using the random string provided by the lab to identify which column was compatible with text data.

4. Testing Methodology

1. Opened the PortSwigger lab and accessed the shop website.
2. Selected a product category.
3. Captured the category request using Burp Suite.
4. Sent the request to Burp Suite Repeater.
5. Located the "category" parameter.
6. Confirmed that the original query returned three columns.
7. Retrieved the random string displayed by the lab.
8. Tested the random string in the first column.
9. Repeated the test in the second and third columns.
10. Compared the responses to identify the text-compatible column.
11. Confirmed that the lab was solved when the requested string appeared in the results.

5. Payloads Used

Step 1 — Confirm the number of columns:

' UNION SELECT NULL,NULL,NULL--

This payload confirms that the UNION query uses three columns.

Step 2 — Test the first column:

' UNION SELECT 'RANDOM_VALUE',NULL,NULL--

Step 3 — Test the second column:

' UNION SELECT NULL,'RANDOM_VALUE',NULL--

Step 4 — Test the third column:

' UNION SELECT NULL,NULL,'RANDOM_VALUE'--

Replace "RANDOM_VALUE" with the exact random string provided by the PortSwigger lab.

The column that returns the requested string without a database error is compatible with text data.

6. Practical Observations

I used Burp Suite Repeater to test the three column positions.

The number of columns remained the same in every UNION SELECT statement.

I compared the application responses to identify which column accepted the random string.

This demonstrated how data-type compatibility affects UNION-based SQL injection.

7. Result

The lab was successfully completed by identifying a text-compatible column and returning the random string provided by the lab.

Status: Completed

8. Key Learning

- Understanding data-type compatibility in UNION attacks.
- Confirming the number of columns returned by a query.
- Testing individual column positions with text values.
- Using a lab-provided random string to verify the result.
- Modifying HTTP requests with Burp Suite Repeater.
- Comparing application responses during SQL injection testing.

9. Security Impact

An attacker may use a text-compatible column in a UNION query to retrieve information from other database tables.

If the application is vulnerable, this can expose sensitive information that should not be publicly accessible.

10. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL statements.
- Validate and safely handle user-controlled parameters.
- Apply least-privilege database permissions.
- Avoid exposing database errors and internal query details.

Practice Environment: PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.