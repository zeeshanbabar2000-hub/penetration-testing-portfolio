SQL Injection — Find a Column Containing Text

1. Lab Overview

- Category: SQL Injection
- Technique: UNION-Based SQL Injection
- Platform: PortSwigger Web Security Academy
- Difficulty: Practitioner
- Injection Point: Product category filter
- Tool: Burp Suite Community Edition
- Status: Completed

2. Objective

The objective of this lab was to identify which column in the original SQL query could accept and display text.

After determining the number of columns, I tested different column positions using a text marker to find a compatible column.

3. Understanding the Technique

A UNION-based SQL injection attack combines the results of two SELECT statements.

Both queries must return the same number of columns, and corresponding columns must have compatible data types.

For example, a query with two columns can be tested using:

SELECT name, description FROM products;

The goal is to identify which result column can display a text value.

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
5. Used the previously identified column count.
6. Tested a text marker in different column positions.
7. Compared the application responses.
8. Identified the column that accepted and displayed the text marker.
9. Confirmed that the lab was solved.

6. Payloads Used

I used a simple text marker to test column compatibility.

First column:

' UNION SELECT 'abc',NULL--

Second column:

' UNION SELECT NULL,'abc'--

The marker "abc" helps identify which column is capable of displaying text in the application response.

7. Additional Payload Examples

The following examples demonstrate the same technique with different text markers.

Example 1:

' UNION SELECT 'test',NULL--

Example 2:

' UNION SELECT NULL,'test'--

Example 3:

' UNION SELECT 'hello',NULL--

The number of NULL values and the marker position must match the column count discovered in the previous lab.

8. Practical Observations

I used Burp Suite Repeater to test text values in different column positions.

A text marker makes it easier to recognise which column is reflected in the application's response.

This technique helps identify a suitable column for retrieving text through a UNION-based SQL injection.

9. Result

Status: Completed

The text-column testing exercise was completed in PortSwigger Web Security Academy.

10. Key Learning

- Understanding UNION column compatibility.
- Identifying columns that accept text values.
- Using harmless text markers during testing.
- Testing different column positions.
- Comparing application responses in Burp Suite Repeater.
- Understanding how UNION-based SQL injection can expose database information.

11. Security Impact

If an application allows user input to modify SQL query structure, an attacker may be able to retrieve information from other database tables.

This can expose sensitive application or database information.

12. Security Recommendations

- Use parameterized queries and prepared statements.
- Avoid constructing SQL statements through string concatenation.
- Validate and safely handle user-controlled input.
- Apply least-privilege database permissions.
- Avoid exposing detailed database errors to users.

Practice Environment: PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.