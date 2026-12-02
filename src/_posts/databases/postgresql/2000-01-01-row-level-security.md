---
title: Enabling Row-Level Security in PostgreSQL®
nav: Row-Level Security
modified_at: 2026-12-02 00:00:00
tags: databases postgresql rls
index: 25
---

Row-level security (RLS) controls which rows a database role can read or
change. Table grants determine which operations the role can perform, and RLS
policies determine which rows those operations can affect.

## Enable Row-Level Security on a Table

[Connect to a test database][database-access] in `psql` as the default Scalingo
PostgreSQL® user. Run `SELECT current_user;` and replace both occurrences of
`app_user` below with the returned role name.

```sql
BEGIN;

CREATE TABLE public.rls_example (
  id integer PRIMARY KEY,
  owner_role name NOT NULL
);

INSERT INTO public.rls_example (id, owner_role)
VALUES (1, 'app_user'), (2, 'another_user');

CREATE POLICY own_rows ON public.rls_example
  USING (owner_role = current_user)
  WITH CHECK (owner_role = current_user);

ALTER TABLE public.rls_example ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.rls_example FORCE ROW LEVEL SECURITY;

GRANT SELECT, INSERT ON public.rls_example TO app_user;

COMMIT;
```

`USING` limits access to existing rows. `WITH CHECK` checks new rows on
inserts and updates. `FORCE ROW LEVEL SECURITY` applies the policy to the
table owner as well. Superusers and roles with `BYPASSRLS` still bypass RLS.
Database users created through the Scalingo dashboard have `rolbypassrls = false`.
See the [PostgreSQL® documentation on row security policies][postgresql-rls].

Grant the application role only the table and sequence privileges it needs,
and review the default grants for future objects. Remove `TRUNCATE` from the
application role because RLS does not restrict it.

Repeat the policy and enablement steps for each new table that needs row
isolation. Create the table and enable RLS in the same migration transaction,
so any automatic table grants take effect with the policy in place.

## Verify the Policy

As the same user, run these statements one at a time in `psql`. The second
`INSERT` should fail. Run `ROLLBACK` after the error to discard the test insert.

```sql
SELECT row_security_active('public.rls_example');  -- true
SELECT * FROM public.rls_example;                 -- Only row 1

BEGIN;

INSERT INTO public.rls_example (id, owner_role)
VALUES (3, current_user);                         -- Succeeds

INSERT INTO public.rls_example (id, owner_role)
VALUES (4, 'another_user');                       -- Rejected by the policy

ROLLBACK;
```

When finished, run `DROP TABLE public.rls_example;` as the table owner to
remove the example table and its policy.

[database-access]: {% post_url platform/databases/2000-01-01-access %}
[postgresql-rls]: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
