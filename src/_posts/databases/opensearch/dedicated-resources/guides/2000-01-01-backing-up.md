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


## Snapshot Backups

### Creating a Scheduled Snapshot

Scalingo creates scheduled snapshots automatically.

### Creating a Manual Snapshot

1. Open your [database dashboard][dashboard] and select **Backups**.
2. If **Create a backup** is available, click it to request a snapshot.
3. Wait for the snapshot to complete before changing your data.

See [Restoring from a snapshot][restoring] to recover to a retained snapshot.

## Dumping the Database {#dumping-indexes}

On Dedicated Resources, dumps are client-managed operations. Connect to the
database and use [elasticsearch-dump][elasticdump] to export your indexes.

You can run the dump from your local or development environment. Configure
the Dedicated Resources firewall to allow connections from that environment
before running the dump.

### From Your Workstation

{% include dedicated_resources_cli_preview.md %}

1. Install [elasticsearch-dump][elasticdump] on your workstation and
   [allowlist the workstation's source IP][accessing] in the database firewall.
2. Get the database [connection URI][connection-uri]:

   ```sh
   OPENSEARCH_URL=$(scalingo --database my-dedicated-db env-get SCALINGO_OPENSEARCH_URL)
   ```

3. Create the dump. Replace `my-index` with the name of the index you want to
   export:

   ```bash
   elasticdump --input="${OPENSEARCH_URL}/my-index" --output=my-index-analyzers.json --type=analyzer
   elasticdump --input="${OPENSEARCH_URL}/my-index" --output=my-index-mappings.json --type=mapping
   elasticdump --input="${OPENSEARCH_URL}/my-index" --output=my-index-data.json --type=data
   ```

Use [multielasticdump][elasticdump] to export several indexes in one operation.

[backup-policies]: {% post_url databases/about/2000-01-01-backup-policies %}
[scheduled-backups]: {% post_url databases/about/2000-01-01-backup-policies %}#hourly-schedules
[dashboard]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard
[accessing]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-accessing %}
[connection-uri]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri
[elasticdump]: https://github.com/elasticsearch-dump/elasticsearch-dump
[restoring]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-restoring %}#restoring-from-a-snapshot
