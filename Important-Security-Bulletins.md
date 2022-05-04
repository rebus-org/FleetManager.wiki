If/when vulnerabilities should be found in Fleet Manager or any of its dependencies, details about the nature of the vulnerability and the affected version(s) will be posted here.

An email with the same information will also be sent to all registered Rebus Pro subscriber contact emails.

## All versions >= 3

At the time of writing, no vulnerabilities are known to exist. 

## Versions < 3

A security review of the codebase was conducted in 2019 by a software engineering trainee specializing in security. It was found that the use of SHA512 as the password hashing algo was a weakness, and so it was changed to BCRYPT with a work factor of 11. Also, a "pepper" (a secret stored outside of the main DB) was introduced to spice password hashing up, in addition to the already used salt stored along with each hashed password.