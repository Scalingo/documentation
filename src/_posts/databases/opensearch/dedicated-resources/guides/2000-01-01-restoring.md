---
title: Restoring Your Scalingo for OpenSearch® Dedicated Resources Database
nav: Restoring
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated backups
index: 6
---


Scalingo for OpenSearch® Dedicated Resources databases are automatically
backed up. You can restore indexes from a
[scheduled backup](#restoring-a-scheduled-backup), a
[manual backup](#restoring-a-manual-backup) or a
[customer-provided dump](#restoring-a-dump).


{% note %}
Please carefully read our [backup policies]({% post_url databases/about/2000-01-01-backup-policies %})
for details about backups retention and important considerations regarding
backups and restorations.
{% endnote %}


## Understanding the Restoration Process

Scalingo uses the OpenSearch® [Snapshot APIs][opensearch-api-snapshot] to
create and restore managed backups. These APIs are unavailable to users.

Here are a few facts that might be worth having in mind when restoring a
Scheduled or a Manual backup:
- OpenSearch® recreates the indexes as they existed at the time of the backup,
  which means restored indexes overwrite their current state (content,
  mappings) with the state recorded in the backup.
- Indexes created after the backup are kept untouched by the restore process.
- If an index already exists and is open, and if its internal UUID does not
  match the backup's index UUID, the restore process fails with an error.
- In the specific case where the existing index matches the backup (same UUID),
  the data and mappings are replaced without errors.

Pause writes before restoring. Wait for the restore to finish and verify the
restored indexes before resuming writes.


<a id="restoring-from-a-snapshot"></a>

## Restoring a Scheduled Backup

{% note %}
Restoring a scheduled backup is only available from the database dashboard.
{% endnote %}

1. From your web browser, open your [database dashboard][db-dashboard]
2. Click the **Backups** tab
3. Locate the **Backups** block
4. In the list of available backups, locate the one you want to restore
5. Click the corresponding **Restore** button
6. Please carefully read the warnings in the popup window
7. Make sure to check the **I understand that this action will permanently
   delete existing data and cannot be cancelled or undone once started.**
   checkbox
8. Validate by clicking the **Confirm** button


## Restoring a Manual Backup

{% note %}
Restoring a manual backup is only available from the database dashboard.
{% endnote %}

To restore a manual backup, follow the [scheduled backup procedure](#restoring-a-scheduled-backup)
and select the manual backup from the list.


## Restoring a Dump

{% note %}
Restoring a dump can only be done from your workstation.
{% endnote %}

### Configuring the Firewall

[Allowlist your workstation's source IP address or range in the destination
database firewall][accessing] before starting the restore.

### From Your Workstation

1. Make sure you have successfully installed
   [elasticsearch-dump][elasticsearch-dump] on your workstation

2. [Create a dump][backup-dump] or make sure you have one at your disposal

3. Get the destination database's [HTTPS connection URI][connection-uri].

4. Store the URI in a local variable:
   ```bash
   export SCALINGO_DB_URL="<connection_URI>"
   ```
   Replace `<connection_URI>` with the URI you retrieved.

5. Restore the database from the dump, using the `elasticdump` command:
   ```bash
   # Restoring analyzers:
   elasticdump \
       --input="<index>-analyzers.json" \
       --output="${SCALINGO_DB_URL}/<index>" \
       --type=analyzer

   # Restoring mappings:
   elasticdump \
       --input="<index>-mappings.json" \
       --output="${SCALINGO_DB_URL}/<index>" \
       --type=mapping

   # Restoring data:
   elasticdump \
       --input="<index>-data.json" \
       --output="${SCALINGO_DB_URL}/<index>" \
       --type=data
   ```
   With `index` being the name of the index to restore.

   Please adjust the above commands to fit your needs. For instance, you may be
   interested in restoring only the data, or in restoring the settings, aliases
   or templates of the index (please refer to [the official
   documentation][elasticsearch-dump] to get an exhaustive list of values to
   use with the `--type` flag).

   It's also possible to restore an index directly from another accessible
   OpenSearch® database. To do so, set the `--input` flag value to the
   connection URI of the source OpenSearch® database, like so:
   ```bash
   elasticdump \
       --input="<source_db_uri>/<index>" \
       --output="${SCALINGO_DB_URL}/<index>" \
       --type=data
   ```
   With `index` being the name of the index to restore and `source_db_uri`
   being the connection URI of the other accessible OpenSearch® database.

6. The elasticsearch-dump project also provides a convenient tool called
   `multielasticdump` to restore multiple indexes at once:
   ```bash
   multielasticdump \
       --direction=load \
       --input="<dump_dir>" \
       --output="${SCALINGO_DB_URL}" \
       --match="<index_regexp>" \
       --includeType="<types>"
   ```
   With `dump_dir` being the source directory, where all dump files are stored,
   `index_regexp` being a regular expression to filter which indexes should be
   restored and `types` being a comma-separated list of types to restore.

After the restore, verify the destination index mappings and document count
before sending application traffic to the destination database.


[opensearch-api-snapshot]: https://docs.opensearch.org/2.19/api-reference/snapshots/index/
[elasticsearch-dump]: https://github.com/elasticsearch-dump/elasticsearch-dump

[db-dashboard]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard
[backup-dump]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-backing-up %}#dumping-indexes
[accessing]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-accessing %}#allowing-access-with-firewall-rules
[connection-uri]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri
