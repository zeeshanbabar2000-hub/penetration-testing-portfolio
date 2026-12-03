# SQL Injection — Retrieving Hidden Data

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** Retrieving Hidden Data
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Injection Point:** Product category filter
- **Tool:** Burp Suite Community Edition
- **Status:** Completed

## 2. Objective

The objective of this lab was to retrieve products that were hidden from the normal product listing by exploiting an SQL injection vulnerability in the category filter.

## 3. Understanding the Query

A simplified version of the application's SQL query looks like this:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

The application normally displays products from the selected category where the `released` value is set to `1`.

By modifying the category parameter, I tested whether I could change the query logic and retrieve products that were not normally displayed.

## 4. Tools Used

- Burp Suite Community Edition
- Burp Suite Repeater
- Web Browser
- PortSwigger Web Security Academy

## 5. Testing Methodology

1. Opened the lab and selected a product category.
2. Intercepted the category request using Burp Suite.
3. Sent the request to Burp Suite Repeater.
4. Located the category parameter in the request.
5. Modified its value with an SQL injection payload.
6. Sent the modified request.
7. Examined the response and product listing.

## 6. Payload Used

The main payload was:

```sql
' OR 1=1--
```

In the HTTP request, the payload was URL-encoded:

```text
'+OR+1=1--
```

### Payload Breakdown

- `'` closes the original SQL string.
- `OR` introduces another condition.
- `1=1` is always true.
- `--` comments out the remaining part of the SQL query.

### Modified Query

The query can be understood as:

```sql
SELECT * FROM products
WHERE category = '' OR 1=1--'
AND released = 1;
```

Because `1=1` is always true, the category condition no longer restricts the results. The comment marker also prevents the remaining condition from being evaluated.

## 7. Additional Payload Examples

**Example 1 — Boolean condition**

```sql
' OR '1'='1'--
```

Uses a condition that always evaluates to true.

**Example 2 — Numeric condition**

```sql
' OR 2=2--
```

Another example of an always-true condition.

**Example 3 — False condition**

```sql
' AND 1=2--
```

Uses a condition that always evaluates to false. This can help compare application responses during testing.

These examples depend on the application's SQL query structure and database syntax.

## 8. Practical Observations

I tested the category parameter through Burp Suite Repeater and observed how changing the SQL condition affected the product results.

The test demonstrated that the application was not safely handling the category input. By changing the query condition, hidden products could be retrieved instead of being restricted by the normal category filter.

## 9. Result

**Status: Completed**

I completed the lab by exploiting the SQL injection vulnerability in the product category filter and retrieving products that were not visible through the normal listing.

## 10. Key Learning

- Identifying SQL injection in a URL parameter.
- Understanding how Boolean conditions change SQL query results.
- Using SQL comments to affect the remaining query.
- Testing and modifying HTTP requests with Burp Suite Repeater.
- Understanding how SQL injection can expose hidden application data.

## 11. Security Impact

An attacker may retrieve records that the application does not intend to display. Depending on the affected query and database permissions, this could expose restricted or sensitive information.

## 12. Security Recommendations

- Use parameterized queries and prepared statements.
- Validate input on the server side.
- Never concatenate untrusted input directly into SQL statements.
- Apply appropriate database permissions.
- Ensure access restrictions are enforced by the application, not only by query filters.
