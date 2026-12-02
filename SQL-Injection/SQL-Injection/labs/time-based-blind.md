# Time-Based Blind SQL Injection

## 1. Lab Overview

- **Category:** Blind SQL Injection
- **Technique:** Time-Based Blind SQL Injection
- **Platform:** PortSwigger Web Security Academy
- **Injection Point:** TrackingId cookie
- **Tool:** Burp Suite Repeater
- **Status:** Completed

## 2. Objective

The objective was to identify a SQL injection vulnerability by observing delays in the application's response.

Time-based blind SQL injection works by making the database wait when a particular SQL expression is executed.

Even if the application does not display database results, response delays can provide evidence that an injected SQL expression has executed.

## 3. Testing Methodology

1. Opened the PortSwigger training lab.
2. Intercepted an HTTP request using Burp Suite.
3. Located the `TrackingId` cookie.
4. Sent the request to Burp Suite Repeater.
5. Modified the cookie value to test SQL expressions.
6. Compared normal response times with delayed responses.
7. Observed an approximately 10-second delay during testing.

## 4. Payload Examples

The following examples use PostgreSQL syntax. They are illustrative examples and are not all confirmed as payloads used in my original lab session.

### Example 1: Basic Time Delay

```sql
'||pg_sleep(10)--
```

**Explanation:**
- `'` closes the original string.
- `||` is PostgreSQL's string concatenation operator.
- `pg_sleep(10)` instructs PostgreSQL to wait approximately 10 seconds.
- `--` comments out the remaining SQL query.

**Expected observation:** The HTTP response may take approximately 10 seconds longer.

### Example 2: Conditional Time Delay — True Condition

```sql
'||(SELECT CASE WHEN (1=1) THEN pg_sleep(10) ELSE pg_sleep(0) END)--
```

**Explanation:**
- `SELECT CASE WHEN` evaluates a condition.
- `1=1` is true.
- `THEN pg_sleep(10)` introduces a 10-second delay.
- `ELSE pg_sleep(0)` introduces no intentional delay when the condition is false.

**Expected observation:** A delay should occur because the condition is true.

### Example 3: Conditional Time Delay — False Condition

```sql
'||(SELECT CASE WHEN (1=2) THEN pg_sleep(10) ELSE pg_sleep(0) END)--
```

**Explanation:**
- `1=2` is false.
- The database selects the `ELSE` branch.
- `pg_sleep(0)` introduces no intentional delay.

**Expected observation:** No intentional 10-second delay should occur.

### Example 4: Testing a Database Condition

```sql
'||(SELECT CASE WHEN (SELECT COUNT(*) FROM users)>0 THEN pg_sleep(10) ELSE pg_sleep(0) END)--
```

**Explanation:**
- `SELECT COUNT(*) FROM users` counts rows in the `users` table.
- `>0` checks whether at least one row exists.
- If the condition is true, the database waits for 10 seconds.
- Otherwise, it does not introduce the intentional delay.

**Expected observation:** A delay can provide indirect evidence that the condition is true, if the table and query are valid in the target database.

## 5. How the Technique Works

1. The application receives a modified input.
2. The injected SQL expression is evaluated by the database.
3. The database waits when the delay condition is met.
4. The server response is delayed.
5. The tester compares response times to identify the behaviour.

The important point is that the delay acts as an indirect information channel.

## 6. Observations

- An approximately 10-second delay was observed during the lab.
- Response-time comparison helped identify time-based behaviour.
- The database did not need to display extracted information directly.
- A repeatable delay is more reliable evidence than a single slow response.

## 7. Result

Successfully completed the PortSwigger time-based blind SQL injection lab.

## 8. Key Learning

- Understanding time-based blind SQL injection.
- Using database delays as an indirect information channel.
- Testing SQL injection through Burp Suite Repeater.
- Understanding PostgreSQL's `pg_sleep()` function.
- Using conditional expressions to test true and false conditions.
- Comparing normal and delayed HTTP responses.

## 9. Security Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input into SQL statements.
- Apply least-privilege database permissions.
- Monitor unusual database execution delays.
- Validate and handle user input safely.

---

**Practice Environment:** PortSwigger Web Security Academy.

All testing was performed in an authorised training environment.

**Documentation note:** The approximately 10-second delay is based on my recorded lab progress. The additional payloads are PostgreSQL learning examples and are not claimed as exact payloads used during the original exercise.
