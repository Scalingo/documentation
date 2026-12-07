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

1. [Install and configure the Scalingo CLI][cli] for the target region.
2. Run `scalingo projects` to find your project ID.
3. List the plans available to your account:

   ```bash
   scalingo database-list-plans --region osc-fr1 opensearch-dr
   ```

4. Choose a plan from the list and provision the database. Replace
   `<project_ID>` with your project ID and use your target region:

   ```bash
   scalingo database-create --region osc-fr1 --type opensearch-dr \
     --plan opensearch-dr-starter-8192 --project <project_ID> --wait my-opensearch
   ```

### Using the Terraform Provider

1. Configure the [Scalingo Terraform Provider][terraform] for the target
   region. Add the following resource and replace `<project_ID>` with your
   project ID. Select a plan available to your account.

   ```hcl
   resource "scalingo_database" "opensearch" {
     name       = "my-opensearch"
     technology = "opensearch-dr"
     plan       = "opensearch-dr-starter-8192"
     project_id = "<project_ID>"
   }
   ```

2. Run `terraform plan` and review the change.
3. Run `terraform apply` to create the database.

### Using the Kubernetes Operator

1. Install the [Scalingo Kubernetes Operator][operator] version 1.5.0 or later
   using the `install.yaml` manifest from its [releases][operator-releases].
2. Store the project owner's Scalingo API token in the
   [Kubernetes Secret][operator-secret] named `scalingo` with key `api_token`.
3. Save the manifest as `my-opensearch.yaml`. Set `projectID` and `region`
   to your project ID and target region. Use a plan available to your account.

   ```yaml
   apiVersion: databases.scalingo.com/v1
   kind: OpenSearch
   metadata:
     name: my-opensearch
   spec:
     authSecret:
       name: scalingo
       key: api_token
     connInfoSecretTarget:
       name: my-opensearch-connection
       prefix: OPENSEARCH
     name: my-opensearch
     plan: opensearch-dr-starter-8192
     region: osc-fr1
     projectID: "<project_ID>"
   ```

4. Apply the resource in the namespace containing the authentication Secret
   and check its status:

   ```bash
   kubectl apply -f my-opensearch.yaml
   kubectl get opensearch my-opensearch
   ```

   When the database is available, the operator writes its connection
   information to the `my-opensearch-connection` Secret. See the [sample
   OpenSearch resource][operator-sample] for network configuration fields.

## Accessing the Scalingo for OpenSearch® Dashboard

Every OpenSearch® database comes with its dedicated dashboard, generally referred
to as **database dashboard**, which is the central place for administrative
tasks such as:

- [Monitoring the database][monitoring] through logs and metrics
- [Managing Collaborators][collaborators]
- [Managing backups][backing-up]

{% include database_dashboard_access_dedicated_resources.md %}


[cli]: {% post_url tools/cli/2000-01-01-start %}
[terraform]: {% post_url tools/2000-01-01-terraform-provider %}
[operator]: {% post_url tools/2000-01-01-kubernetes-operator %}
[operator-releases]: https://github.com/Scalingo/scalingo-operator/releases
[operator-secret]: https://github.com/Scalingo/scalingo-operator/blob/main/README.md#create-secret
[operator-sample]: https://github.com/Scalingo/scalingo-operator/blob/main/config/samples/databases_v1_opensearch.yaml
[monitoring]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-monitoring %}
[collaborators]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-managing-collaborators %}
[backing-up]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-backing-up %}
