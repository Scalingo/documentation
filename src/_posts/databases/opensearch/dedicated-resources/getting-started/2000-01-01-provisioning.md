---
title: Provisioning a Scalingo for OpenSearch® Dedicated Resources Database
nav: Provisioning
modified_at: 2026-12-07 00:00:00
tags: databases opensearch dedicated
index: 1
---

{% include database_architecture_models.md engine="OpenSearch®" %}

You can provision an OpenSearch® Dedicated Resources database using the
[dashboard](#using-the-dashboard), [CLI](#using-the-command-line),
[Terraform Provider](#using-the-terraform-provider) or
[Kubernetes Operator](#using-the-kubernetes-operator).


## Provisioning

{% include dedicated_resources_availability.md %}

Only the project owner can provision a Dedicated Resources database in the
project.

### Using the Dashboard

{% include database_provisioning_dedicated_resources_dashboard.md engine="OpenSearch" %}

### Using the Command Line (Preview) {#using-the-command-line}

{% include dedicated_resources_cli_preview.md %}


1. Make sure you have correctly [set up the Scalingo command line tool][cli] for the target region
2. From the command line, list the plans available for `opensearch-dr`:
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
3. Locate the `ID` corresponding to the plan you want to deploy (for example
   `opensearch-dr-starter-8192`)
4. Provision the database:
   ```bash
   scalingo database-create --type opensearch-dr --plan <plan_ID> <database_name>
   ```
   The output should look like this:
   ```text
   -----> Your opensearch-dr database 698e082f968c27dfb8a27521 ('my-dedicated-database') is being provisioned…
   ```
5. Database provisioning typically takes 15–30 minutes

Optionally you can use `--wait` in order to make the command synchronous.
```bash
scalingo database-create --type opensearch-dr --plan <plan_ID> --wait <database_name>
```

To provision the database in a specific project, run `scalingo projects` to
find the project ID and add `--project <project_ID>` before the database name.

### Using the Terraform Provider

1. Place the following `resource` block in your Terraform file to create the
   database:
   ```tf
   resource "scalingo_database" "my-dedicated-database" {
     name       = "my-dedicated-database"
     technology = "opensearch-dr"
     plan       = "opensearch-dr-starter-8192"
   }
   ```
   In this example, we create a dedicated OpenSearch Starter 8G database named
   `my-dedicated-database`. We could have done the same with another plan.
   To provision the database in a specific project, add `project_id` to the
   resource block.
2. Run `terraform plan` and check if the result looks good
3. If so, run `terraform apply`
4. Database provisioning typically takes 15–30 minutes

### Using the Kubernetes Operator

1. Deploy the [Scalingo Kubernetes Operator][operator] version 1.5.0 or later
   in your cluster using the installation manifest `install.yaml` from the
   [latest release][operator-releases].

2. Create a Scalingo API token as the project owner and store it in a
   Kubernetes Secret, as documented in [Create Secret][operator-secret].

3. Create a custom resource to provision your dedicated OpenSearch database:

   ```yaml
   apiVersion: databases.scalingo.com/v1
   kind: OpenSearch
   metadata:
     labels:
       app.kubernetes.io/name: scalingo-operator
       app.kubernetes.io/managed-by: kustomize
     name: my-dedicated-database
   spec:
     # Secret read by operator
     authSecret:
       name: scalingo
       key: api_token

     # Secret written by operator
     connInfoSecretTarget:
       name: my-dedicated-database-secret
       prefix: OPENSEARCH

     # Network configuration
     networking:
       internet_access:
         enabled: true
       outscale:
         oks:
           net_peering: false
       firewall:
         rules:
           - type: "custom_range"
             cidr: "198.51.100.25/32"
             label: "My workstation"

     name: my-dedicated-database
     plan: opensearch-dr-starter-8192
     region: osc-fr1
   ```

   This example provisions a dedicated OpenSearch database named
   `my-dedicated-database` on the `opensearch-dr-starter-8192` plan and writes
   its connection information to the `my-dedicated-database-secret` Kubernetes
   Secret. You can use another `opensearch-dr-*` plan instead. Replace
   `198.51.100.25/32` with the IP range to allow through the firewall. To
   provision the database in a specific project, add `projectID` to `spec`.

4. Save the resource as `my-dedicated-database.yaml`, then apply it in the
   namespace containing the authentication Secret and wait for provisioning
   to complete:

   ```bash
   kubectl apply -f my-dedicated-database.yaml
   ```

5. Database provisioning typically takes 15–30 minutes

To find the database URL in the generated Secret, run:
```bash
kubectl describe secret my-dedicated-database-secret
kubectl get secret my-dedicated-database-secret -o jsonpath='{.data}' | grep OPENSEARCH
```

Decode the URL value with `base64 --decode`.

For a complete manifest (including all available fields), use the official
[OpenSearch sample resource][operator-sample].


## Accessing the Scalingo for OpenSearch® Dashboard

Every OpenSearch® database comes with its dedicated dashboard, generally referred
to as **database dashboard**, which is the central place for administrative
tasks such as:

- [Monitoring the database][monitoring] through logs and metrics
- [Managing Collaborators][collaborators]
- [Managing backups][backing-up]

{% include database_dashboard_access_dedicated_resources.md %}


[cli]: {% post_url tools/cli/2000-01-01-start %}
[operator]: {% post_url tools/2000-01-01-kubernetes-operator %}
[operator-releases]: https://github.com/Scalingo/scalingo-operator/releases
[operator-secret]: https://github.com/Scalingo/scalingo-operator/blob/main/README.md#create-secret
[operator-sample]: https://github.com/Scalingo/scalingo-operator/blob/main/config/samples/databases_v1_opensearch.yaml
[monitoring]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-monitoring %}
[collaborators]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-managing-collaborators %}
[backing-up]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-backing-up %}
