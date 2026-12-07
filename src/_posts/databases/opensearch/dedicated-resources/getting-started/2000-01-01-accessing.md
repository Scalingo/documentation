---
title: Accessing Your Scalingo for OpenSearch® Dedicated Resources Database
nav: Accessing
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated
index: 3
---

By default the deployed database is completely private and is not reachable by
any entity. Access configuration should be configured to allow database clients
to reach it. Either it is an application using the database, or a database
administration tool like a console or a web client.

## Allowing Access with Firewall Rules

Dedicated Resources databases are protected by a deny-by-default firewall.
To allow inbound connections, you must add explicit firewall rules for each
trusted source.

### Using the Database Dashboard

1. From your web browser, [open your database dashboard]({% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard)
2. Select the **Settings** tab
3. In the **Settings** submenu, select **Internet Access**
4. In the **Firewall rules** block, click **New rule**
5. Select the rule type:
   - **Custom CIDR IPv4** to allow specific public IP addresses or ranges
   - **Scalingo `<region>` region** to allow traffic from Scalingo apps in that region
6. Repeat as needed for each trusted source
7. Connect using the database [connection URI]({% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri)

### Using the Command Line (Preview) {#using-the-command-line}

{% include dedicated_resources_cli_preview.md %}

Then:

```bash
# List the existing rules
scalingo --database <db-name> database-firewall-rules

# Add a new rule to the database based on a CIDR or a managed range
scalingo --database <db-name> database-firewall-rules-add --cidr "198.51.100.25/32" --label "My workstation"
scalingo --database <db-name> database-firewall-rules-add --managed-range mr-scalingo-osc-fr1

# Remove an existing rule to restrict access
scalingo --database <db-name> database-firewall-rules-remove <rule-id>

# List existing managed ranges which are maintained by Scalingo
scalingo --database <db-name> database-firewall-managed-ranges
```

### How the Firewall Works

The firewall follows an allowlist model: you define allowed source networks
with CIDR notation (single IPs or ranges), and only matching sources can reach
the database endpoint.

You can configure up to **30 firewall rules** per
database, and rule changes usually propagate in around 2 minutes.

{% note %}
Contact our support team if you need to increase the firewall rule limit.
{% endnote %}

Here are common CIDR formats you can use in firewall rules:

- Single IP: `203.0.113.10/32` (`/32` means one exact IPv4 address)
- IP range: `203.0.113.0/24` (`/24` means a subnet of 256 IPv4 addresses)
- Allow all (not recommended): `0.0.0.0/0` (`/0` means all IPv4 addresses; this
  effectively disables firewall filtering)

### Allowing Scalingo Apps To Reach a Dedicated Resources Database

If a Scalingo app must connect to a Dedicated Resources database, you need to
allow inbound connections from the app [region's egress IP addresses][egress].

To keep the service simple and maintenance-free, Scalingo provides a
**managed rule** type that automatically allowlists egress IPs for a region.

Two managed rules are available:

- `Scalingo osc-fr1 region`
- `Scalingo osc-secnum-fr1 region`

Workflow:

1. Identify the app region (for example `osc-fr1` or `osc-secnum-fr1`).
2. Add the matching **managed rule** in the Dedicated Resources firewall.
3. Add custom CIDR rules only for additional non-Scalingo sources (office IPs,
   VPN, etc.).

A database in `osc-fr1` can accept traffic from an app in `osc-secnum-fr1` (and
the other way around) as long as the corresponding managed rule is present.

{% note %}
With managed rules, Scalingo maintains the underlying egress IP list for you.
You do not need to manually track egress IP changes for these rules.
{% endnote %}


## Creating an Outscale Net Peering

You can create an [Outscale Net Peering][outscale-net-peering] between the
Dedicated VPC of your database and an Outscale VPC from another Outscale
account in the same region.

See [Network Exposure][network-exposure] for the different ways to expose
your database and connect to it.

{% note %}
Using Net Peering does not remove the need for firewall rules. You must allow
the private IP ranges from your own networks.
{% endnote %}

This feature is currently available from the Scalingo CLI only and requires
preview features to be enabled.


1. Enable preview features in your shell:

   ```bash
   export SCALINGO_PREVIEW_FEATURES=true
   ```

2. Fetch the database network configuration:

   ```bash
   scalingo --database <database_name> database-network-configuration
   ```

3. From the fetched information, create the Outscale Net Peering from your
   Outscale account and copy the generated ID, for example `pcx-123456789`.

4. Register the Outscale Net Peering on the database:

   ```bash
   scalingo --database <database_name> database-net-peerings-add --outscale-net-peering-id pcx-123456789
   ```

5. Configure your Outscale VPC to route traffic to the database IP range. Update
   both the Security Group and the Route Table rules.

6. Get your [private peering endpoint][database-endpoints] address to build your connection chain through the Net Peering.


## Using curl

1. Allow your workstation's source IP address in the [database firewall](#allowing-access-with-firewall-rules).
2. Get the database [connection URI][connection-uri].
3. Use `curl` to check the cluster health:

   ```bash
   curl --fail-with-body --silent --show-error '<connection_URI>/_cluster/health'
   ```

   Replace `<connection_URI>` with your database's HTTPS connection URI.


## Using Third Party Tools

Before using a third-party tool, configure the [firewall rules](#allowing-access-with-firewall-rules)
to allow connections from the client's source network.

### Using OpenSearch® Dashboards

Follow the [OpenSearch® Dashboards guide][opensearch-dashboards] and configure
the application with the database [connection URI][connection-uri].

[connection-uri]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-connecting %}#getting-the-connection-uri
[egress]: {% post_url platform/networking/public/2000-01-01-egress %}
[database-endpoints]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-endpoints %}#private-peering-rw
[outscale-net-peering]: {% post_url databases/about/2000-01-01-network-exposure %}#outscale-net-peering

[network-exposure]: {% post_url databases/about/2000-01-01-network-exposure %}
[opensearch-dashboards]: {% post_url databases/opensearch/ingesting-logs/2000-01-01-opensearch-dashboards %}
