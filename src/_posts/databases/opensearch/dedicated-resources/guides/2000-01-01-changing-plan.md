---
title: Changing Plan of a Scalingo for OpenSearch® Dedicated Resources Database
nav: Changing Plan
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated
index: 4
---

At Scalingo, Dedicated Resources plan names identify:

1. a database ***type***: `opensearch-dr`
2. a ***class***: either `starter`, `business` or `enterprise` (learn more about
   [service classes][service-classes])
3. a ***size***: specifying the amount of RAM available with the plan, in MB.

You can increase the plan size or switch to an available service class at
the same or a larger size. The plan size cannot decrease.


## Understanding the Plan Change Process

A plan change can affect the RAM per node, the number of nodes, or both. Check
the target plan's [topology][high-availability] before changing service class.

Allow about 15 minutes for a plan change.

### Single-node to Single-node (Scale-up)

Choose a larger Starter plan to increase RAM while keeping a single node.

| From topology         | To topology           | To size     | Downtime | Typical duration |
|-----------------------|-----------------------|-------------|----------|------------------|
| Single-node (Starter) | Single-node (Starter) | Larger only | **Yes**  | ~15 minutes      |

### Single-node to Multi-node Cluster (Scale-out)

Moving from Starter to a Business or Enterprise plan adds nodes. Review the
[index replica settings][index-replicas] to use the extra nodes for replicas.

| From topology         | To topology                                 | To size        | Downtime | Typical duration |
|-----------------------|---------------------------------------------|----------------|----------|------------------|
| Single-node (Starter) | Multi-node cluster (Business or Enterprise) | Same or larger | **No**   | ~15 minutes      |

### Multi-node Cluster to Multi-node Cluster

Business has three nodes and Enterprise has five. When changing service class,
check that the new cluster can allocate the replicas defined for your indexes.

| From topology | To topology | To size        | Downtime | Typical duration |
|---------------|-------------|----------------|----------|------------------|
| Business      | Business    | Larger only    | **No**   | ~15 minutes      |
| Enterprise    | Enterprise  | Larger only    | **No**   | ~15 minutes      |
| Business      | Enterprise  | Same or larger | **No**   | ~15 minutes      |
| Enterprise    | Business    | Same or larger | **No**   | ~15 minutes      |

### Multi-node Cluster to Single-node (Scale-in)

Starter has one node. OpenSearch® cannot allocate a replica shard on the
same node as its primary, so review your replica settings before switching.

| From topology                               | To topology           | To size | Downtime      | Typical duration |
|---------------------------------------------|-----------------------|---------|---------------|------------------|
| Multi-node cluster (Business or Enterprise) | Single-node (Starter) | Same    | **No**        | ~15 minutes      |
| Multi-node cluster (Business or Enterprise) | Single-node (Starter) | Larger  | **Yes**       | ~15 minutes      |
| Multi-node cluster (Business or Enterprise) | Single-node (Starter) | Smaller | Not supported | N/A              |


## Using the Dashboard

1. From your web browser, open your [dashboard][database-dashboard]
2. Click on the **Settings** tab
3. Locate the **Database plan** block and click on the **Change plan** button
4. Select the new plan
5. Click the **Finish** button
6. Validate by clicking the **Confirm plan change** button


## Using the Command Line (Preview)

{% include dedicated_resources_cli_preview.md %}

1. Make sure you have correctly [setup the Scalingo command line tool][cli]
2. From the command line, list your databases:
   ```bash
   scalingo databases
   ```
3. Locate the ID of the database you want to scale.
4. From the command line, list the plans available for `opensearch-dr`:
   ```bash
   scalingo database-list-plans opensearch-dr
   ```
   The output should look like this:
   ```text
   +----------------------------+------------+
   | ID                         | NAME       |
   +----------------------------+------------+
   | opensearch-dr-starter-8192 | Starter 8G |
   ...
   ```
5. Locate the `ID` corresponding to the plan you want to scale to
6. Change plan with:
   ```bash
   scalingo database-upgrade <database_ID> opensearch-dr-starter-8192
   ```

Optionally you can use `--wait` in order to make the command synchronous.
```bash
scalingo database-upgrade --database <database_name> --wait opensearch-dr-starter-8192
```

## Using the Terraform Provider

1. Update the `plan` property of the corresponding Resource block in your
   Terraform file to scale the database:
   ```tf
   resource "scalingo_database" "my-dedicated-database" {
     name       = "my-dedicated-database"
     technology = "opensearch-dr"
     plan       = "opensearch-dr-starter-8192"
   }
   ```
   In this example, we switch the `my-dedicated-database` resource to a selected Dedicated Resources plan.
2. Run `terraform plan` and check that Terraform will update the existing
   database.
3. If so, run `terraform apply`


## Using the Kubernetes Operator

For a database managed by the Scalingo Kubernetes Operator, update
`spec.plan` in the `OpenSearch` resource and apply the manifest. Check the
resource status with `kubectl get opensearch <resource_name>`.

[database-dashboard]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard
[high-availability]: {% post_url databases/opensearch/about/2000-01-01-ha %}#high-availability-setups
[index-replicas]: {% post_url databases/opensearch/2000-01-01-managing-indexes %}#choosing-the-number-of-replicas
[cli]: {% post_url tools/cli/2000-01-01-start %}
[service-classes]: {% post_url databases/about/2000-01-01-service-classes %}
