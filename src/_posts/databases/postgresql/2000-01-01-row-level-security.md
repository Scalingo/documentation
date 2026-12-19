---
title: Enabling Row-Level Security in PostgreSQL®
nav: Row-Level Security
modified_at: 2026-12-10 00:00:00
tags: databases postgresql rls
index: 25
---

Row-level security (RLS) controls which rows a database role can read or
change. Table grants determine which operations the role can perform, and RLS
policies determine which rows those operations can affect.

## Enable Row-Level Security on a Table

Create a separate database user named `rls_app` on your test database using the
instructions for [Shared Resources][shared-users] or
[Dedicated Resources][dedicated-users]. You will use this role to test the policy.

[Connect to the database][database-access] in `psql` as the default Scalingo
PostgreSQL® user. This user creates and owns the example table.

```sql
BEGIN;

CREATE TABLE public.rls_example (
  id integer PRIMARY KEY,
  owner_role name NOT NULL
);

INSERT INTO public.rls_example (id, owner_role)
VALUES (1, 'rls_app'), (2, 'another_user');

CREATE POLICY own_rows ON public.rls_example TO rls_app
  USING (owner_role = current_user)
  WITH CHECK (owner_role = current_user);

ALTER TABLE public.rls_example ENABLE ROW LEVEL SECURITY;

REVOKE ALL PRIVILEGES ON public.rls_example FROM rls_app;
GRANT SELECT, INSERT ON public.rls_example TO rls_app;

COMMIT;
```

`USING` limits access to existing rows. `WITH CHECK` checks new rows on
inserts and updates. Table owners bypass RLS by default and can change or
disable their table's policies. Keep table ownership with the role that runs
your migrations and use a separate role for your application. Superusers and
roles with `BYPASSRLS` always bypass RLS. See the
[PostgreSQL® documentation on row security policies][postgresql-rls].

The example removes any direct grants on this table to `rls_app` before granting
`SELECT` and `INSERT`. Review the privileges your application role receives
through role memberships, grants to `PUBLIC`, and default privileges on future
tables. RLS does not restrict `TRUNCATE`, so make sure the application role
cannot truncate tables protected by RLS.

Repeat the policy and enablement steps for each new table that needs row
isolation. Create the table and enable RLS in the same migration transaction,
so any automatic table grants take effect with the policy in place.

## Verify the Policy

After setup, exit the table owner's `psql` session with `\q` to free its
connection slot. Connect using the `rls_app` credentials and run these statements
one at a time. The second `INSERT` should fail because of the policy. Run
`ROLLBACK` after the error to discard the test insert.

```sql
SELECT row_security_active('public.rls_example');  -- true
SELECT has_table_privilege('public.rls_example', 'TRUNCATE');  -- false
SELECT * FROM public.rls_example;                 -- Only row 1

BEGIN;

INSERT INTO public.rls_example (id, owner_role)
VALUES (3, current_user);                         -- Succeeds

INSERT INTO public.rls_example (id, owner_role)
VALUES (4, 'another_user');                       -- Rejected by the policy

ROLLBACK;
```

When finished, exit the `rls_app` session with `\q` and reconnect as the table
owner. Run `DROP TABLE public.rls_example;` to remove the table and its policy.

## Plan for Concurrent Connections

Your plan limits [concurrent connections][connection-limits], and PostgreSQL®
reserves some slots for privileged roles. When sizing connection pools, count
connections across all application instances and leave room for migrations and
manual sessions within the slots available to your database users.

[shared-users]: {% post_url databases/postgresql/shared-resources/guides/2000-01-01-managing-users %}#creating-a-new-user
[dedicated-users]: {% post_url databases/postgresql/dedicated-resources/guides/2000-01-01-managing-users %}#creating-a-new-user
[database-access]: {% post_url platform/databases/2000-01-01-access %}
[connection-limits]: {% post_url databases/postgresql/about/2000-01-01-features %}#concurrent-connection-limits
[postgresql-rls]: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
