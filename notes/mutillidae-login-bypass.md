# Mutillidae login bypass attempt (blocked)

Goal: bypass the login form at /mutillidae/index.php?page=login.php using SQL injection.

What worked:
- A single quote in the username field broke the query, and Mutillidae displayed the full SQL statement (error-based SQL injection).
- The comment payload admin'# was accepted by the database: the query ended at username='admin'.

What blocked the bypass:
- The query fails with "Table 'metasploit.accounts' doesn't exist".
- The database reset page reported no PHP or MySQL errors and executed every query successfully.
- The metasploit database exists, but SHOW TABLES returns no tables, both before and after a reset.

Conclusion:
The login bypass could not be confirmed. The cause appears to be a lab configuration issue
with the database rather than the injection point. The error-based SQL injection finding is
still confirmed by the error screen (screenshots/07-mutillidae-sqli-error.png).
