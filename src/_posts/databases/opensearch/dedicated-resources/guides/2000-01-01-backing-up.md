---
title: Backing Up Your Scalingo for OpenSearch® Dedicated Resources Database
nav: Backing Up
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated backups
index: 5
---

Scalingo for OpenSearch® Dedicated Resources databases include automated and
managed backups. Scalingo takes scheduled snapshots and keeps them according
to your database's [service class][scheduled-backups].

{% note %}
See our [backup policies][backup-policies] for backup retention and
considerations when backing up and restoring a database.
{% endnote %}


## Understanding the Backup Processes

Backups capture a point-in-time state of one or more indexes, including
settings, mappings, and data. They are stored in remote object storage
accessible only to Scalingo.

The OpenSearch® [Snapshot APIs][opensearch-api-snapshot] are unavailable.


## Scheduled Backups

### Creating a Scheduled Backup

Scalingo creates scheduled backups automatically.

### Downloading a Scheduled Backup

{% note %}
You cannot download a scheduled backup. To get a local copy of your
indexes, see [Dumping Indexes](#dumping-indexes).
{% endnote %}


## Manual Backups

### Creating a Manual Backup

#### Using the Database Dashboard

1. Open your [database dashboard][dashboard] and select **Backups**.
2. If **Create a backup** is available, click it to request a snapshot.
3. Wait for the snapshot to complete before changing your data.

See [Restoring from a snapshot][restoring] to recover to a retained snapshot.

### Downloading a Manual Backup

{% note %}
You cannot download a manual backup. To get a local copy of your
indexes, see [Dumping Indexes](#dumping-indexes).
{% endnote %}


## Dumping Indexes

OpenSearch® does not provide any official tool to dump the content of a
database. However, the open source community has created very useful tools to
fill this gap. The [elasticsearch-dump][elasticsearch-dump] project provides
two of them: `elasticdump` and `multielasticdump`. We usually
advise to rely on them to dump indexes from an OpenSearch® database to your
workstation or to another OpenSearch® database.

For more comprehensive help about these tools, please refer to [the official
documentation][elasticsearch-dump].

{% note %}
- Dumping OpenSearch® indexes can only be done from your workstation.
- Please make sure the workstation from which you are conducting the operations
  has enough storage space!
{% endnote %}

### Configuring the Firewall

[Allowlist your workstation's source IP address or range in the database
firewall][accessing] before starting the dump.

### From Your Workstation

1. Make sure you have successfully installed
   [elasticsearch-dump][elasticsearch-dump] on your workstation
2. Get the database [HTTPS connection URI][connection-uri].
3. Store the URI in a local variable:
   ```bash
   export SCALINGO_DB_URL="<connection_URI>"
   ```
   Replace `<connection_URI>` with the URI you retrieved.
4. Run the following commands to create a dump of a single index, including
   analyzers, mappings, and data:
   ```bash
   # Dump analyzers:
   elasticdump \
       --input="${SCALINGO_DB_URL}/<index>" \
       --output=<index>-analyzers.json \
       --type=analyzer

   # Dump mappings:
   elasticdump \
       --input="${SCALINGO_DB_URL}/<index>" \
       --output=<index>-mappings.json \
       --type=mapping

   # Dump data:
   elasticdump \
       --input="${SCALINGO_DB_URL}/<index>" \
       --output=<index>-data.json \
       --type=data
   ```
   With `index` being the name of the index you want to dump.

   Please adjust the above commands to fit your needs. For instance, you may be
   interested in dumping only the data, or in dumping the settings, aliases or
   templates of the index (please refer to [the official
   documentation][elasticsearch-dump] to get an exhaustive list of values to
   use with the `--type` flag).

   It's also possible to dump an index directly to another accessible
   OpenSearch® database. To do so, set the `--output` flag value to the
   connection URI of the destination OpenSearch® database, like so:
   ```bash
   elasticdump \
       --input="${SCALINGO_DB_URL}/<index>" \
       --output="<destination_db_uri>/<index>" \
       --type=data
   ```
   With `index` being the name of the index to dump and `destination_db_uri`
   being the connection URI of the destination OpenSearch® database.
5. The elasticsearch-dump project also provides a convenient tool called
   `multielasticdump` to create a dump of multiple indexes at once:
   ```bash
   multielasticdump \
       --direction=dump \
       --input="${SCALINGO_DB_URL}" \
       --output=<dump_dir> \
       --match=<index_regexp> \
       --includeType=<types>
   ```
   With `dump_dir` being the destination directory, where all files are
   stored, `index_regexp` being a regular expression to filter which indexes
   should be dumped and `types` being a comma-separated list of types to
   dump.


[backup-policies]: {% post_url databases/about/2000-01-01-backup-policies %}
[scheduled-backups]: {% post_url databases/about/2000-01-01-backup-policies %}#retention-policy-for-scheduled-backups
[dashboard]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard
[accessing]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-accessing %}
[connection-uri]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri
[elasticdump]: https://github.com/elasticsearch-dump/elasticsearch-dump
[restoring]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-restoring %}#restoring-from-a-snapshot
[opensearch-api-snapshot]: https://docs.opensearch.org/docs/2.19/api-reference/snapshots/index/
