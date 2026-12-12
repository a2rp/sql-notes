| [Previous: Prepare Statements for Repeated Queries](./067-prepare-statements-for-repeated-queries.md) | [All chapters](./) | [Next: Choose SQL Data Types with Care](./069-choose-sql-data-types-with-care.md) |
| --- | :---: | ---: |

# 068 - Connect to a Hosted Database

**Course section:** Secure database access  
**Prerequisites:** Chapter 067 - Prepare Statements for Repeated Queries  
**Core idea:** A hosted database runs on a managed or remote server, so network access, credentials, backups, and permissions must be configured deliberately.

## Local and hosted databases

A local database is reachable on the same computer or private development environment. A hosted database runs on infrastructure provided by a cloud or hosting provider. It may be managed for patching, backups, scaling, and monitoring, depending on the service plan.

## Connection settings

An application commonly needs:
- Hostname or endpoint.
- Port.
- Database name.
- Username or identity.
- Password or another authentication method.
- TLS options when required.

Store sensitive credentials in environment variables or a secret manager. Do not commit live passwords, private keys, or production connection strings to source control.

## Restrict network access

Prefer private networking or an allowlist of trusted application addresses. Avoid exposing a database port to the entire internet. Use encrypted connections when supported and required by the provider.

## Use separate environments

Keep development, testing, and production databases separate. Use different credentials and least-privileged accounts. Verify the target environment before running migrations or destructive commands.

## Operate responsibly

Review provider documentation for backups, restore procedures, allowed connections, maintenance, storage, monitoring, and costs. Managed hosting does not eliminate the need to protect data or test restores.

## Common mistakes

- Committing credentials to a repository.
- Opening inbound access to every IP address without necessity.
- Reusing an administrator account in application code.
- Pointing development tools at production accidentally.
- Assuming hosting automatically includes a tested backup.

## Solved review questions

1. **What connection details are commonly needed?** Endpoint, port, database, credentials, and security settings.
2. **Where should secrets live?** In a secret manager or protected environment configuration, not source control.
3. **Should a database port be public to everyone?** No, restrict network access.
4. **Does managed hosting remove backup responsibility?** No, understand and test the recovery plan.

## Solved exercises

### Exercise 1 - Identify a secret

A database password in a committed `.env` file is exposed to anyone with repository access. Remove it from the current source and rotate the credential if it was real.

### Exercise 2 - Limit an application role

A read-only reporting page should connect with SELECT permissions on the needed data, not a database owner account.

### Exercise 3 - Restrict network access

Allow connections only from the application environment or a private network where possible. Avoid a universal `0.0.0.0/0` rule.

### Exercise 4 - Separate environments

Use independent development and production databases with separate secrets and access policies.

## Solved coding challenge - Configure a connection without hardcoding secrets

~~~text
DB_HOST=db.example.internal
DB_PORT=5432
DB_NAME=learning
DB_USER=learning_app
DB_PASSWORD=<provided by secret manager>
~~~

Load these settings from the deployment environment. The placeholder text is instructional, not a literal production password. Add local secret files to the appropriate ignore rules.

## Further practice

Create a deployment checklist covering TLS, network allowlisting, least privilege, secret rotation, backups, and restore testing for your chosen database host.

| [Previous: Prepare Statements for Repeated Queries](./067-prepare-statements-for-repeated-queries.md) | [All chapters](./) | [Next: Choose SQL Data Types with Care](./069-choose-sql-data-types-with-care.md) |
| --- | :---: | ---: |

## References

- [PostgreSQL connection strings](https://www.postgresql.org/docs/current/libpq-connect.html)
