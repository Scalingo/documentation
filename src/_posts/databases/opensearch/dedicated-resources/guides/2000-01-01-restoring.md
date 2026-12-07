---
title: Restoring Your Scalingo for OpenSearch® Dedicated Resources Database
nav: Restoring
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated backups
index: 6
---

Scalingo for OpenSearch® Dedicated Resources databases are automatically
backed up. You can restore indexes from a managed
[snapshot](#restoring-from-a-snapshot) or from a
[customer-provided dump](#restoring-a-dump).


## Restoring from a snapshot

A managed snapshot restores indexes to the state captured by that snapshot.

{% warning %}
Pause writes before restoring. A restore can replace changes made since the
snapshot and interrupt access to the indexes being restored.
{% endwarning %}

### Using the Database Dashboard

1. Open your [database dashboard][dashboard] and select **Backups**.
2. Select the snapshot you want to restore and click **Restore**, if
   available.
3. Review the confirmation before starting the restore.

If the dashboard does not offer a restore action, [contact Scalingo
Support][support] with the database name and the recovery point you need.

After restoration, check the cluster health and verify the restored indexes
before resuming writes.

## Restoring a Dump

Use this procedure from your workstation to import an index dump from OpenSearch®
or a compatible Elasticsearch® database.

### Configuring the Firewall

[Allowlist your workstation's source IP address or range in the destination
database firewall][accessing] before starting the restore.

### From Your Workstation

1. Make sure you have successfully installed
   [elasticsearch-dump][elasticsearch-dump] on your workstation

2. [Create a dump][backing-up-dumping] or make sure you have one at your disposal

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
       --input=<index>-analyzers.json \
       --output="${SCALINGO_DB_URL}/<index>" \
       --type=analyzer

   # Restoring mappings:
   elasticdump \
       --input=<index>-mappings.json \
       --output="${SCALINGO_DB_URL}/<index>" \
       --type=mapping

   # Restoring data:
   elasticdump \
       --input=<index>-data.json \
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
       --input=<dump_dir> \
       --output="${SCALINGO_DB_URL}" \
       --match=<index_regexp> \
       --includeType=<types>
   ```
   With `dump_dir` being the source directory, where all dump files are stored,
   `index_regexp` being a regular expression to filter which indexes should be
   restored and `types` being a comma-separated list of types to restore.

After the restore, verify the destination index mappings and document count
before sending application traffic to the new database.


[dashboard]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard
[accessing]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-accessing %}
[connection-uri]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri
[backing-up-dumping]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-backing-up %}#dumping-indexes
[elasticdump]: https://github.com/elasticsearch-dump/elasticsearch-dump
[support]: mailto:support@scalingo.com
