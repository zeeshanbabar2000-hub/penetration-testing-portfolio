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

After determining the number of columns returned by the original query, I used UNION SELECT statements to test which column was compatible with a string value.

3. Understanding the Query

A UNION-based SQL injection requires both SELECT statements to return the same number of columns.

The data types of corresponding columns must also be compatible.

To identify a text-compatible column, I used a test string such as "abc" in different column positions while keeping the other positions as NULL.

4. Testing Methodology

1. Opened the PortSwigger lab and accessed the shop website.
2. Selected a product category.
3. Captured the category request using Burp Suite.
4. Sent the request to Burp Suite Repeater.
5. Located the "category" parameter.
6. Used the previously identified column count.
7. Tested a string value in different column positions.
8. Compared the application responses.
9. Identified the column that accepted text.
10. Confirmed that the lab was solved.

5. Payloads Used

I used a test string to check whether a column could accept text.

Example payload for two columns:

' UNION SELECT 'abc',NULL--

I then tested the text value in the second column:

' UNION SELECT NULL,'abc'--

Payload Breakdown

- "'" closes the original SQL string.
- "UNION" combines the results of two SELECT statements.
- "SELECT" starts the second query.
- "'abc'" provides a test string.
- "NULL" acts as a placeholder for another column.
- "--" comments out the remaining part of the original query.

6. Practical Observations

I used Burp Suite Repeater to test different column positions.

The number of columns remained the same in each UNION SELECT statement.

I compared the responses to identify which column accepted the text value.

This helped me understand how column data types affect UNION-based SQL injection.

7. Result

The lab was successfully completed by identifying a column that could accept text data.

Status: Completed

8. Key Learning

- Understanding data-type compatibility in UNION attacks.
- Identifying text-compatible columns.
- Using string values to test column positions.
- Keeping the same number of columns in UNION SELECT statements.
- Modifying HTTP requests with Burp Suite Repeater.
- Comparing application responses during SQL injection testing.

9. Security Impact

An attacker may use a text-compatible column in a UNION query to retrieve database information.

If the application is vulnerable, this can expose sensitive information stored in other database tables.

10. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL statements.
- Validate and safely handle user-controlled parameters.
- Apply least-privilege database permissions.
- Avoid exposing database errors and internal query details.

Practice Environment: PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.