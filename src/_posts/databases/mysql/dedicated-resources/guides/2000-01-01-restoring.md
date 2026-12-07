---
title: Restoring Your Scalingo for MySQL® Dedicated Resources Database
nav: Restoring
modified_at: 2026-12-04 00:00:00
tags: databases mysql dedicated
index: 7
---


Scalingo for MySQL® Dedicated Resources databases are automatically backed up.
Point-in-time recovery (PITR) lets you restore your database to a specific point
within your plan's [Recovery Window][recovery-window].

You can restore your database either from a managed
[continuous backup](#restoring-from-a-continuous-backup),
or from a [customer-provided dump](#restoring-from-a-customer-provided-dump).


## Restoring from a continuous backup

Point-in-Time Recovery is a fully managed restore operation available from the
database dashboard or the Scalingo command line tool.

{% warning %}
- Point-in-Time Recovery requires the database to be completely stopped
  during the restoration, resulting in downtime.
- Each Point-in-Time Recovery starts a new continuous backup timeline.
  Previous points in time remain restorable within the recovery window,
  including those containing changes discarded by the recovery.
- Restoring to a point in time on the new timeline is only possible once
  the new full backup is complete.
{% endwarning %}

Scalingo creates a new full backup after each recovery. How long it takes
depends on the size of the database. Scalingo continues to record database
changes while the backup runs. Once the backup is complete, you can restore to
points in time recorded while it was running.

### Using the Database Dashboard

1. From your web browser, open your [database dashboard][database-dashboard]
2. Click the **Backups** tab
3. Locate the **Point-in-Time Recovery** block
4. Click the **Start a PiTR** button
5. Pick a timezone, then a date and time (**default timezone is your browser timezone**)
6. Make sure to check the **I understand that this action will permanently
   delete existing data and cannot be cancelled or undone once started.**
   checkbox
7. Validate by clicking the **Confirm** button

### Using the Command Line (Preview)

1. [Set up the Scalingo command line tool][cli].
2. Enable preview features in your shell:
   ```sh
   export SCALINGO_PREVIEW_FEATURES=true
   ```
3. Get the database's recovery window:
   ```sh
   scalingo --database my-dedicated-db-id database-pitr-recovery-window
   ```
4. Restore the database to a point in time within the recovery window. Specify
   the time in [RFC 3339][rfc3339] format, to the second:
   ```sh
   scalingo --database my-dedicated-db-id database-pitr-restore 2026-12-01T16:10:00Z
   ```
5. Type `y` when prompted to confirm the restoration.

## Restoring from a customer-provided dump

On Dedicated Resources, [dump][backing-up-dumping] restore is a client-managed operation.
You must connect to the database yourself and run standard MySQL® tools
(`mysql`).

{% warning %}
Restoring a dump over an existing database requires application downtime.
Stop application access to the database until the restore is complete.
{% endwarning %}

You can run the restore from your local or development environment.
In both cases, you must configure the Dedicated Resources firewall to allow
connections from your chosen source before running the restore.

{% warning %}
Restoring a dump can overwrite existing data. Make sure you understand the
impact before importing the dump.
{% endwarning %}

### From Your Workstation

1. Make sure your source IP (or range) is allowlisted in the database firewall
   ```sh
   scalingo --database my-dedicated-db-id database-firewall-rules-add --cidr 203.0.113.0/24 --label "Office network"
   # or directly the public ip of the workstation:
   scalingo --database my-dedicated-db-id database-firewall-rules-add --cidr <public IP>/32 --label "My workstation"
   # wait for the database to be reachable from workstation
   ```
2. Get the database [connection URI][connection-uri]
   ```sh
   scalingo --database my-dedicated-db-id env-get SCALINGO_MYSQL_URL
   ```
3. Restore the dump:
   ```sh
   mysql --user=<user> --password --host=<hostname> --port=<port> --ssl-mode=REQUIRED <dbname> < dump.sql
   ```

   Use the user, hostname, port and database name from the connection URI.
   Enter the database password when prompted.

[cli]: {% post_url tools/cli/2000-01-01-start %}
[rfc3339]: https://www.rfc-editor.org/rfc/rfc3339
[database-dashboard]: {% post_url databases/mysql/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-mysql-dashboard
[connection-uri]: {% post_url databases/mysql/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri
[backing-up-dumping]: {% post_url databases/mysql/dedicated-resources/guides/2000-01-01-backing-up %}#dumping-the-database

[recovery-window]: {% post_url databases/about/2000-01-01-backup-policies %}#recovery-window-for-pitr
