---
title: Changing Plan of a Scalingo for OpenSearch® Dedicated Resources Database
nav: Changing Plan
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated
index: 4
---

At Scalingo, all databases plans are identified using a name made of two or
three parts separated by a dash (-). This name is made of:

1. a database ***type***: `opensearch-dr`
2. a ***class***: either `starter`, `business` or `enterprise` (learn more about
   [service classes][service-classes])
3. a ***size***: specifying the amount of RAM available with the plan, in MB.

You can change your Scalingo for OpenSearch® Dedicated Resources Database plan
whenever you want. The operation is launched instantly, no manual input is
required.

Service class changes are supported in both directions (scale-out or scale-in)
for a given size. **You can increase the size of your database, but you cannot
move to a smaller size.**

The impact on your application and the downtime vary depending on several
factors such as the current plan being used and the one you wish to change for
(see below for further information).


## Understanding the Plan Change Process

Plan changes can combine two dimensions:

- Topology:
  - **Single-node** (`Starter`)
  - **Multi-node cluster** (`Business` and `Enterprise`)
- Size (RAM per node)

Allow about 30 minutes for a plan change.

### Single-node to Single-node (Size Increase) {#single-node-to-single-node-scale-up}

This covers `Starter` to `Starter` when increasing size.

| From topology | To topology | To size | Downtime | Typical duration |
|---------------|-------------|---------|----------|------------------|
| Single-node (`Starter`) | Single-node (`Starter`) | Larger only | **Yes** | ~30 minutes |

### Single-node to Multi-node Cluster (Scale-out)

This covers moves from `Starter` to `Business` or `Enterprise`. Review your
[index replica settings][index-replicas] to use the extra nodes for replicas.

| From topology | To topology | To size | Downtime | Typical duration |
|---------------|-------------|---------|----------|------------------|
| Single-node (`Starter`) | Multi-node (`Business`/`Enterprise`) | Same or Larger | **No** | ~30 minutes |

### Multi-node Cluster to Multi-node Cluster

This covers `Business` <-> `Enterprise`, as well as size increases within the
same class. When changing service class, check that the new cluster can
allocate the replicas defined for your indexes.

| From topology | To topology | To size | Downtime | Typical duration |
|---------------|-------------|---------|----------|------------------|
| `Business` | `Business` | Larger only | **No** | ~30 minutes |
| `Enterprise` | `Enterprise` | Larger only | **No** | ~30 minutes |
| `Business` | `Enterprise` | Same or Larger | **No** | ~30 minutes |
| `Enterprise` | `Business` | Same or Larger | **No** | ~30 minutes |

### Multi-node Cluster to Single-node (Scale-in)

This covers moves from `Business` or `Enterprise` to `Starter`. Review your
replica settings before switching to a single node. OpenSearch® cannot
allocate a replica shard on the same node as its primary.

| From topology | To topology | To size | Downtime | Typical duration |
|---------------|-------------|---------|----------|------------------|
| Multi-node (`Business`/`Enterprise`) | Single-node (`Starter`) | Same | **No** | ~30 minutes |
| Multi-node (`Business`/`Enterprise`) | Single-node (`Starter`) | Larger | **Yes** | ~30 minutes |
| Multi-node (`Business`/`Enterprise`) | Single-node (`Starter`) | Smaller | Not supported | N/A |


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
3. Locate the `ID` of the database you want to scale (for example
   `699d6312565f770d0a6cdab3`).
4. From the command line, list the plans available for `opensearch-dr`:
   ```bash
   scalingo database-list-plans opensearch-dr
   ```
   The output should look like this:
   ```text
   ┌────────────────────────────────┬────────────────┐
   │ ID                             │ NAME           │
   ├────────────────────────────────┼────────────────┤
   │ opensearch-dr-starter-4096     │ Starter 4G     │
   │ opensearch-dr-starter-8192     │ Starter 8G     │
   │ opensearch-dr-starter-16384    │ Starter 16G    │
   ...
   ```
5. Locate the `ID` corresponding to the plan you want to scale to (for example
   `opensearch-dr-starter-8192`)
6. Change plan with:
   ```bash
   scalingo database-upgrade <database_ID> <plan_ID>
   ```
   Example:
   ```bash
   scalingo database-upgrade 699d6312565f770d0a6cdab3 opensearch-dr-starter-8192
   ```
   The output should look like this:
   ```text
   -----> Your opensearch-dr database 699d6312565f770d0a6cdab3 ('my-dedicated-database') is being upgraded…
   ```

Optionally you can use `--wait` in order to make the command synchronous.
```bash
scalingo database-upgrade --wait 699d6312565f770d0a6cdab3 opensearch-dr-starter-8192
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
   In this example, we switch the `my-dedicated-database` resource to the OpenSearch Starter 8G plan.
2. Run `terraform plan` and check if the result looks good
3. If so, run `terraform apply`


## Using the Kubernetes Operator

For a database managed by the Scalingo Kubernetes Operator, update
`spec.plan` in the `OpenSearch` resource and apply the manifest. Check the
resource status with `kubectl get opensearch <resource_name>`.

[database-dashboard]: {% post_url databases/opensearch/dedicated-resources/getting-started/2000-01-01-provisioning %}#accessing-the-scalingo-for-opensearch-dashboard
[index-replicas]: {% post_url databases/opensearch/2000-01-01-managing-indexes %}#choosing-the-number-of-replicas
[cli]: {% post_url tools/cli/2000-01-01-start %}
[service-classes]: {% post_url databases/about/2000-01-01-service-classes %}
