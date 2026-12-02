# SQL Injection — Retrieve Hidden Data

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** WHERE Clause Manipulation
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Injection Point:** Product category parameter
- **HTTP Method:** GET
- **Tool:** Burp Suite Community Edition
- **Status:** Completed (confirm practical result before publishing)

## 2. Objective

The objective is to exploit an SQL injection vulnerability in the product category filter.

The application normally displays products belonging to a selected category. It also hides products that have not yet been released.

The goal is to manipulate the SQL query and make the application display unreleased products.

## 3. Understanding the Original SQL Query

The application uses a query similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

### Query explanation

- `SELECT *` retrieves all columns.
- `FROM products` identifies the database table.
- `category = 'Gifts'` filters products by category.
- `released = 1` displays only released products.

The vulnerability occurs because the application inserts user-controlled input into the SQL query without safely parameterizing it.

## 4. Tools Required

- Burp Suite Community Edition
- Web browser
- PortSwigger Web Security Academy

Burp Suite Community Edition is sufficient for this lab. Manual request modification can be performed using Repeater.

## 5. Testing Methodology

1. Open the PortSwigger training lab.
2. Visit the product listing page.
3. Select a product category, such as Gifts.
4. Open Burp Suite.
5. Intercept the request using Proxy.
6. Identify the `category` parameter.
7. Send the request to Repeater.
8. Modify the category parameter with an SQL injection payload.
9. Send the modified request.
10. Compare the returned products with the original response.

Example original request:

```http
GET /filter?category=Gifts HTTP/2
```

## 6. Main Working Payload

**Official PortSwigger solution:**

```sql
'+OR+1=1--
```

Decoded SQL input:

```sql
' OR 1=1--
```

### Payload explanation

- `'` closes the original SQL string.
- `OR` introduces an additional condition.
- `1=1` is always true.
- `--` comments out the remaining SQL query.

### Modified query concept

```sql
SELECT * FROM products
WHERE category = '' OR 1=1--'
AND released = 1;
```

The database evaluates the condition `1=1` as true. The remaining release restriction is commented out.

As a result, the application can return products from all categories, including unreleased products.

## 7. Additional Payload Examples

These examples demonstrate alternative Boolean conditions. They are illustrative variations, not separately confirmed as tested in the original lab.

### Example 1 — Always-True String Condition

```sql
' OR 'a'='a'--
```

Explanation:

- `'a'='a'` compares identical strings.
- The condition evaluates to true.
- `OR` changes the filtering logic.
- `--` comments out the remaining query.

### Example 2 — Numeric True Condition

```sql
' OR 2>1--
```

Explanation:

- `2>1` is true.
- The additional condition can cause the query to return more records.
- The comment removes the remaining SQL restriction.

### Example 3 — False-Condition Test

```sql
' OR 1=2--
```

Explanation:

- `1=2` is false.
- This provides a useful comparison against an always-true condition.
- The response can help demonstrate how Boolean conditions influence query results.

**Important:** The official lab payload is the primary solution. Alternative examples depend on the SQL query context and database behaviour.

## 8. Expected Observations

When the official payload works:

- The original category restriction is bypassed.
- Products from multiple categories may appear.
- Unreleased products become visible.
- The application response contains more product records than the normal filtered response.
- PortSwigger marks the lab as solved when its objective is achieved.

## 9. Result

The objective is to display one or more unreleased products.

Record the following after practical verification:

- Payload used successfully.
- HTTP response observed.
- Whether unreleased products appeared.
- Whether the lab displayed the solved status.

## 10. Key Learning

- Understanding SQL injection in a WHERE clause.
- Understanding Boolean-based SQL injection.
- Manipulating application filtering logic.
- Understanding SQL comment syntax.
- Using Burp Suite Repeater for manual testing.
- Recognising how unsafe SQL construction can expose hidden records.

## 11. Security Impact

An attacker may manipulate application filtering conditions and access records that should not be visible.

This can expose unreleased products or other restricted database records.

## 12. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input into SQL statements.
- Validate user input on the server side.
- Enforce access restrictions independently of user-controlled filters.
- Apply least-privilege database permissions.
- Monitor unusual database queries and errors.

---

**Practice Environment:** PortSwigger Web Security Academy.

All testing must be performed in authorised training environments.

**Documentation note:** The official solution payload is distinguished from additional illustrative examples. Only personally verified payloads and observations should be reported as practical results.
