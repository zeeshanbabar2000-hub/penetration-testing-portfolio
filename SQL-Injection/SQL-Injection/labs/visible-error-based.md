# Visible Error-Based SQL Injection

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** Visible Error-Based SQL Injection
- **Platform:** PortSwigger Web Security Academy
- **Database:** PostgreSQL
- **Injection Point:** `TrackingId` cookie
- **Tool:** Burp Suite Repeater
- **Status:** Completed

## 2. Objective

The objective was to retrieve the administrator password by exploiting verbose database error messages.

## 3. Testing Methodology

1. Intercepted a request using Burp Suite.
2. Located the `TrackingId` cookie.
3. Sent the request to Repeater.
4. Used a single quote to trigger a database syntax error.
5. Used SQL comment characters to control the remaining query.
6. Tested the `CAST()` function.
7. Used a subquery to retrieve the administrator username and password.
8. Used the exposed credential to log in and complete the lab.

## 4. Payloads

**Test SQL injection:**

```sql
'--
```

**Test integer conversion:**

```sql
' AND 1=CAST((SELECT 1) AS int)--
```

**Retrieve username:**

```sql
' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int)--
```

**Retrieve password:**

```sql
' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

## 5. Payload Explanation

- `'` closes the original SQL string.
- `AND` adds a condition.
- `1=` creates a Boolean comparison.
- `CAST()` converts a value into another data type.
- `SELECT` retrieves information from the database.
- `password` selects the password column.
- `users` identifies the database table.
- `LIMIT 1` restricts the result to one row.
- `AS int` attempts to convert the password string into an integer.
- `--` comments out the remaining SQL query.

## 6. How Information Was Exposed

The database attempted to convert a text value into an integer.

Because a password is a string, the conversion failed.

The PostgreSQL error message included the original text value, exposing information from the database.

This allowed the administrator password to be retrieved directly through the error response.

## 7. Important Observation

The original TrackingId value could cause the injected query to exceed a character limit.

Removing the original cookie value provided more room for the SQL payload.

The `LIMIT 1` clause also prevented the subquery from returning multiple rows.

## 8. Result

Successfully completed the PortSwigger Visible Error-Based SQL Injection lab by extracting the administrator credential through a PostgreSQL type-conversion error.

## 9. Key Learning

- Understanding visible error-based SQL injection.
- Using PostgreSQL `CAST()` for error-based extraction.
- Retrieving database values through error messages.
- Understanding SQL comments and subqueries.
- Recognising information disclosure risks.

## 10. Security Recommendations

- Use parameterized queries.
- Never concatenate untrusted input into SQL statements.
- Do not expose detailed database errors to users.
- Log errors securely on the server.

---

**Practice Environment:** PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.

*Payload sequence reconstructed from the official PortSwigger lab solution; exact individual request history was not retained.*
