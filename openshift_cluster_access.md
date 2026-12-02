---

copyright:
  years: 2014, 2026
lastupdated: "2026-12-02"

keywords: openshift, clusters, access, endpoint, private, public, vpe, satellite, terraform, webhooks, admission control

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}

# Access overview
{: #access_cluster}
{: help}
{: support}

After your {{site.data.keyword.openshiftlong_notm}} cluster is created, you can connect to it using several access methods depending on your cluster infrastructure, network configuration, and automation requirements. Use this overview to choose the right access path for your environment and explore the topics in this section.
{: shortdesc}

## Before you begin
{: #access-prereqs}

1. [Install the IBM Cloud CLI, the OpenShift CLI (`oc`), and required plug-ins](/docs/openshift?topic=openshift-cli-install).
1. If you haven't created a cluster yet, [create one now](/docs/openshift?topic=openshift-clusters). Otherwise, proceed to the next step.
1. If your network is protected by a corporate firewall, [allow access to the required API endpoints and ports](/docs/openshift?topic=openshift-firewall#corporate).
1. Verify your cluster is healthy by running `ibmcloud oc cluster get -c CLUSTER_NAME_OR_ID`. A healthy cluster shows `State: normal`. If you see a different state, see [Debugging clusters](/docs/openshift?topic=openshift-debug_clusters).
1. If your {{site.data.keyword.cloud_notm}} account uses multifactor authentication (MFA), ensure it is enabled at the account level. For instructions, see [Enabling MFA](/docs/iam?topic=iam-enablemfa).

## Choosing an access method
{: #access-method-choose}

The right access method depends on your cluster infrastructure type (VPC, Classic, or {{site.data.keyword.satelliteshort}}), whether your cluster has a public or private cloud service endpoint, and how you connect to the {{site.data.keyword.cloud_notm}} network.

Not sure which infrastructure type you have? In the {{site.data.keyword.cloud_notm}} console, go to **OpenShift → Clusters**, click your cluster, and check the **Infrastructure** field on the Overview tab — it shows **VPC**, **Classic**, or **Satellite**. To check whether your cluster has a public or private service endpoint, look at the **Public Service Endpoint URL** and **Private Service Endpoint URL** fields on the same page, or run `ibmcloud oc cluster get -c CLUSTER_NAME_OR_ID` and check those fields in the output.
{: tip}

| Access method | Infrastructure | Description | Use when |
| --- | --- | --- | --- |
| [Public cloud service endpoint](/docs/openshift?topic=openshift-cluster-access-public) | VPC, Classic | Connect to the cluster master over the public internet | Your cluster has an enabled public service endpoint and you connect outside the {{site.data.keyword.cloud_notm}} private network |
| [Private cloud service endpoint — VPC](/docs/openshift?topic=openshift-cluster-access-private-vpc) | VPC | Connect directly to the cluster private service endpoint across the VPC private network | Your VPC cluster is private-only and you connect through a VPC VPN gateway or Direct Link |
| [Virtual Private Endpoint (VPE) gateway](/docs/openshift?topic=openshift-cluster-access-vpe) | VPC | Connect to your cluster master by using a VPE gateway IP address in your VPC subnets | Your VPC cluster uses VPE gateways for private master and console connectivity |
| [Private cloud service endpoint — Classic](/docs/openshift?topic=openshift-access-private-classic) | Classic | Connect directly to the cluster private service endpoint across the IBM Cloud classic private network | Your Classic cluster is private-only and you connect through Classic VPN or Direct Link |
| [Satellite cluster service URL](/docs/openshift?topic=openshift-cluster-access-satellite) | Satellite | Connect through the cluster service URL or {{site.data.keyword.satelliteshort}} Link endpoint | Your cluster runs on {{site.data.keyword.satelliteshort}} infrastructure |
| [API key or service ID](/docs/openshift?topic=openshift-cluster-access-automation) | All | Authenticate non-interactively by using service IDs and API keys | You run CI/CD pipelines, automation scripts, or workload services |
| [Assigning cluster access by using Terraform](/docs/openshift?topic=openshift-terraform-setup) | All | Provision and manage cluster access policies as code | You manage cluster access declaratively using HashiCorp Terraform |
| [Admission controllers and webhooks](/docs/openshift?topic=openshift-access_webhooks) | All | Intercept, mutate, and validate API requests to the cluster master | You need advanced policy enforcement, resource validation, or security webhooks |
{: caption="Cluster access methods" caption-side="bottom"}

## Access methods by infrastructure
{: #access-by-infrastructure}

Explore each access topic in this section based on your infrastructure and networking requirements.

### Public network access
{: #access-summary-public}

- **[Public cloud service endpoint](/docs/openshift?topic=openshift-cluster-access-public)**: Connect to your cluster master directly over the internet by using the public service endpoint. Suitable for development clusters or environments where workers and clients communicate over public routes.

### Private network access
{: #access-summary-private}

- **[Private cloud service endpoint — VPC](/docs/openshift?topic=openshift-cluster-access-private-vpc)**: Connect to your private-only VPC cluster master over the {{site.data.keyword.cloud_notm}} private network using VPN or Direct Link.
- **[Virtual Private Endpoint (VPE) gateway](/docs/openshift?topic=openshift-cluster-access-vpe)**: Route cluster API server and web console traffic privately through VPE gateway endpoints provisioned inside your VPC subnets.
- **[Private cloud service endpoint — Classic](/docs/openshift?topic=openshift-access-private-classic)**: Connect to your private Classic cluster master through the IBM Cloud Classic private network.
- **[Satellite cluster access](/docs/openshift?topic=openshift-cluster-access-satellite)**: Connect to clusters running on {{site.data.keyword.satelliteshort}} infrastructure using the cluster service URL, location private network, or {{site.data.keyword.satelliteshort}} Link endpoints. Note that for locations managed from Chennai (`in-che`), accessing the OpenShift API via `--endpoint link` requires a VPC with a Virtual Private Endpoint (VPE) gateway.

### Automation and Infrastructure as Code
{: #access-summary-automation}

- **[Automating cluster access with API keys or service IDs](/docs/openshift?topic=openshift-cluster-access-automation)**: Set up non-interactive authentication for automated builds, scripts, and service-to-service communication without interactive login prompts.
- **[Assigning cluster access by using Terraform](/docs/openshift?topic=openshift-terraform-setup)**: Manage IAM policies, service IDs, and cluster user access programmatically using the {{site.data.keyword.cloud_notm}} Provider for Terraform.

### API governance and admission control
{: #access-summary-admission}

- **[Admission controllers and webhooks](/docs/openshift?topic=openshift-access_webhooks)**: Configure validating and mutating admission webhooks to intercept API requests before objects are persisted in the cluster master `etcd` store.

## Managing web console access and advanced networking
{: #access-advanced-config}

To further customize access to the {{site.data.keyword.redhat_openshift_notm}} web console, OAuth server, or secure private tunnels, review the following companion topics:

| Configuration topic | Infrastructure | When to use |
| --- | --- | --- |
| [Setting the OAuth access type](/docs/openshift?topic=openshift-setting-oauth-access-type) | VPC | Configure how the {{site.data.keyword.redhat_openshift_notm}} console and OAuth server are exposed for private VPC clusters |
| [Configuring security group rules for VPE gateway console access](/docs/openshift?topic=openshift-console-apiserver-oauthvpe) | VPC | Add security group rules to allow VPN and client connections to the API server and OAuth VPE gateways |
| [Accessing private clusters by using WireGuard VPN](/docs/openshift?topic=openshift-cluster-access-wireguard) | Classic, VPC | Securely connect to private-only clusters from outside {{site.data.keyword.cloud_notm}} using a WireGuard VPN tunnel |
{: caption="Advanced console and access configuration" caption-side="bottom"}
