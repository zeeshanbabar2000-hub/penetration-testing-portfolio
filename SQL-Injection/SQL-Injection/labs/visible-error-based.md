# Visible Error-Based SQL Injection

## 1. Lab Overview

- **Category:** SQL Injection
- **Technique:** Visible Error-Based SQL Injection
- **Platform:** PortSwigger Web Security Academy
- **Database:** PostgreSQL
- **Injection Point:** `TrackingId` cookie
- **Tools:** Burp Suite Community Edition and Repeater
- **Status:** Completed

## 2. Objective

The objective of this lab was to retrieve the administrator password by exploiting detailed PostgreSQL error messages.

I tested whether the application exposed database information when an injected SQL expression caused a type-conversion error.

## 3. Testing Methodology

1. Opened the PortSwigger lab in the browser.
2. Captured a request containing the `TrackingId` cookie.
3. Sent the request to Burp Suite Repeater.
4. Modified the cookie value to test SQL injection.
5. Used a single quote to trigger a database error.
6. Tested the PostgreSQL `CAST()` function.
7. Used subqueries to retrieve database values.
8. Examined the error message to identify the exposed information.
9. Used the retrieved administrator credential to log in and complete the lab.

## 4. Payloads Used

### Basic SQL injection test

```sql
'--
```

This was used to test how the application handled the modified SQL expression.

### Test integer conversion

```sql
' AND 1=CAST((SELECT 1) AS int)--
```

This tested the use of `CAST()` in the injected query.

### Retrieve administrator username

```sql
' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int)--
```

### Retrieve administrator password

```sql
' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

## 5. Payload Explanation

- `'` closes the original SQL string.
- `AND` adds another condition.
- `CAST()` converts a value into another data type.
- `SELECT` retrieves information from the database.
- `username` and `password` identify the database columns.
- `users` identifies the database table.
- `LIMIT 1` restricts the result to one row.
- `AS int` attempts to convert the selected value into an integer.
- `--` comments out the remaining SQL query.

## 6. How Information Was Exposed

PostgreSQL attempted to convert a text value into an integer.

Because the username and password values were strings, the conversion failed.

The verbose database error message included the original text value. This exposed information from the database through the application's response.

I used this behaviour to retrieve the administrator credential.

## 7. Important Observations

- The application exposed detailed PostgreSQL error messages.
- The `CAST()` function was useful for triggering type-conversion errors.
- The error response revealed database values that were not normally displayed.
- The original `TrackingId` value could cause the injected query to exceed a character limit.
- Removing the original cookie value provided more room for the SQL payload.

## 8. Result

**Status: Completed**

I successfully completed the PortSwigger Visible Error-Based SQL Injection lab.

I retrieved the administrator credential through a PostgreSQL type-conversion error and used it to log in to the administrator account.

## 9. Key Learning

- Understanding visible error-based SQL injection.
- Using PostgreSQL `CAST()` for error-based extraction.
- Retrieving database values through error messages.
- Working with SQL comments and subqueries.
- Understanding how verbose errors can expose sensitive information.
- Using Burp Suite Repeater to test modified HTTP requests.

## 10. Security Impact

Detailed database errors can expose usernames, passwords, and other sensitive information.

An attacker may exploit these messages to retrieve database values without direct access to the database.

## 11. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL statements.
- Do not expose detailed database errors to users.
- Log errors securely on the server.
- Apply least-privilege database permissions.

**Practice Environment:** PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.
