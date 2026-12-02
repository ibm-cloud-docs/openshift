---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-02"

keywords: openshift, classic, vpc, migrate, replatform, api key, IAM, permissions, access policies, prerequisites

subcollection: openshift

content-type: howto

---

{{site.data.keyword.attribute-definition-list}}

# Checking API key permissions for migration
{: #vpc-migrate-api-key-permissions}

[Classic infrastructure]{: tag-classic-inf}

Before you start a Classic-to-VPC migration, confirm that the owner of the {{site.data.keyword.cloud_notm}} IAM API key for your cluster has the access that the migration requires.
{: shortdesc}

The migration acts on your behalf by using the {{site.data.keyword.cloud_notm}} IAM API key that is stored for the cluster's region, account, and resource group. The key has no permissions of its own. It inherits the access of its owner, which is either a user or a service ID. If the owner lacks any of the access that is listed in [Required permissions](#vpc-migrate-api-key-permissions-required), migration operations fail.

## Step 1: Identify the API key owner
{: #vpc-migrate-api-key-permissions-owner}

Find the owner of the API key that {{site.data.keyword.openshiftlong_notm}} uses for the cluster's region and resource group.

1. Log in to your account. If you use a federated ID, include the `--sso` option.

    ```sh
    ibmcloud login --sso
    ```
    {: pre}

2. Target the region and resource group of the cluster.

    ```sh
    ibmcloud target -g RESOURCE_GROUP -r REGION
    ```
    {: pre}

3. Get the API key information for the cluster. You must have the **Viewer** platform access role for the cluster.

    ```sh
    ibmcloud oc api-key info --cluster CLUSTER_NAME_OR_ID [--output json]
    ```
    {: pre}

    The output includes the name and email address of the API key owner. In the next step, use the email address as `USER_ID`.

## Step 2: Check the permissions of the owner
{: #vpc-migrate-api-key-permissions-check}

Access can come from the following sources. Check all of them.

- Access policies that are assigned directly to the user.
- Access policies of the access groups that the user belongs to.
- Account ownership, which gives full access without any access policies.

### From the console
{: #vpc-migrate-api-key-permissions-check-ui}
{: ui}

1. In the {{site.data.keyword.cloud_notm}} console, click **Manage** > **Access (IAM)** > **Users** and select the API key owner.
2. Click the **Access** tab.
    - The **Access groups** table lists the access groups that the user belongs to.
    - The **Access policies** table lists the policies that are assigned directly to the user.
3. To inspect the policies of an access group, click **Manage** > **Access (IAM)** > **Access groups**, select the group, and click the **Access** tab.
4. If the API key owner is a service ID, click **Manage** > **Access (IAM)** > **Service IDs**, select the service ID, and click the **Access** tab.

### From the CLI
{: #vpc-migrate-api-key-permissions-check-cli}
{: cli}

1. List the policies that are assigned directly to the user.

    ```sh
    ibmcloud iam user-policies USER_ID
    ```
    {: pre}

2. List the access groups that the user belongs to, and then list the policies of each access group.

    ```sh
    ibmcloud iam access-groups -u USER_ID
    ```
    {: pre}

    ```sh
    ibmcloud iam access-group-policies ACCESS_GROUP_NAME
    ```
    {: pre}

3. Optional: For an account-wide view of all user policies in JSON format, run the following command.

    ```sh
    ibmcloud iam access-policies --type user --output json
    ```
    {: pre}

4. If the API key owner is a service ID instead of a user, run the following commands.

    ```sh
    ibmcloud iam service-policies SERVICE_ID
    ```
    {: pre}

    ```sh
    ibmcloud iam access-groups -s SERVICE_ID
    ```
    {: pre}

## Required permissions
{: #vpc-migrate-api-key-permissions-required}

The API key owner must have the following access for all migration operations.

| Service | `--service-name` | Required role | Used for |
|---------|------------------|---------------|----------|
| {{site.data.keyword.openshiftlong_notm}} | `containers-kubernetes` | **Administrator** platform role and **Manager** service role (`cluster-admin`) on both Classic and VPC clusters | Cluster, worker pool, ALB, add-on, kubeconfig, and KMS operations. Applying RBAC and workloads. Copying cluster IAM policies. |
| Classic infrastructure | Not applicable (Classic infrastructure permissions) | Permissions to read VLAN subnets and cluster details | Reading Classic subnets by VLAN for Classic clusters. |
| {{site.data.keyword.vpc_full}} | `is` | **Editor** | Creating VPCs, subnets, address prefixes, and public gateways. Reading zones and load balancers. |
| {{site.data.keyword.cos_full_notm}} | `cloud-object-storage` | **Writer**, with permission to create buckets | Creating the `mig-CLUSTER_ID` bucket and reading and writing cluster metadata objects. |
| IAM Identity Service | `iam-identity` | **Administrator** | API key use. Trusted profile rules, links, and identities. |
| IAM Access Management | `iam-access-management` | **Editor**. The **Administrator** role is required to grant the **Administrator** role on a target service. | Reading and creating access policies and authorization policies. |
| Context-based restrictions | `context-based-restrictions` | **Editor** or **Administrator** | Reading and creating context-based restriction rules and network zones. |
| Tagging and Search | `ghost-tags` and `global-search-tagging` | **Editor** | Searching resources and attaching user tags and access tags. |
| {{site.data.keyword.cloud_notm}} Backup and Recovery Service (BRS) | `backup-recovery` | **Manager** | Backup connector, data source registration, protection groups, backup, and restore. |
| Resource Controller on BRS | `resource-controller` | **Viewer** | Reading the BRS resource instance (`GET /v2/resource_instances/{id}`). |
| {{site.data.keyword.secrets-manager_full_notm}} | `secrets-manager` | **Reader** | Ingress secrets: registering and linking {{site.data.keyword.secrets-manager_short}} instances. {{site.data.keyword.openshiftlong_notm}} performs these operations. |
| Resource group | Resource group access policy | **Viewer**, on the cluster's resource group and the BRS resource group | Accessing resources in those resource groups. |
{: caption="Access that the API key owner requires for migration" caption-side="bottom"}

### Service-to-service authorizations
{: #vpc-migrate-api-key-permissions-s2s}

{{site.data.keyword.openshiftlong_notm}} calls {{site.data.keyword.secrets-manager_short}} and {{site.data.keyword.keymanagementserviceshort}} on your behalf. The migration service does not call them directly. In addition to the roles in the previous table, your account must have service-to-service authorization policies that allow the following access.

- `containers-kubernetes` to access `kms`, if your clusters use KMS encryption.
- `containers-kubernetes` to access `secrets-manager`, if your clusters use {{site.data.keyword.secrets-manager_short}}.

Without these authorizations, {{site.data.keyword.openshiftlong_notm}} requests fail even when the API key owner has the **Reader** role for {{site.data.keyword.secrets-manager_short}}.

## Next steps
{: #vpc-migrate-api-key-permissions-next}

After you confirm the API key owner's access, [assess your Classic cluster](/docs/openshift?topic=openshift-vpc-migrate-assess).
