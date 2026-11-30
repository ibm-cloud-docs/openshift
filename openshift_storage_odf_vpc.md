---

copyright:
  years: 2014, 2026
lastupdated: "2026-11-30"


keywords: openshift, openshift data foundation, openshift container storage, ocs

subcollection: openshift

---


{{site.data.keyword.attribute-definition-list}}




# Deploying OpenShift Data Foundation on VPC clusters
{: #deploy-odf-vpc}

OpenShift Data Foundation is a highly available storage solution that you can use to manage persistent storage for your containerized workloads in {{site.data.keyword.openshiftlong}} clusters.
{: shortdesc}

For virtualization workloads, [OpenShift Virtualization Service](/docs/openshift?topic=openshift-rovs-overview) includes ODF pre-configured with local NVME storage, eliminating the need for manual setup. See [Getting started with Virtualization Service](/docs/openshift?topic=openshift-rovs-getting-started).
{: tip}

Installing OpenShift Data Foundation from OperatorHub is not supported on {{site.data.keyword.Bluemix_notm}} clusters. To install ODF, complete the following steps to deploy the cluster add-on.
{: important}

Minimum required permissions
:   `Administrator` platform access role
:   `Manager` service access role for the cluster in {{site.data.keyword.containerlong_notm}}.

ODF is supported on private-only VPC clusters beginning with cluster version `4.16.23_1546_openshift` for CoreOS workers and `4.16.21_1544_openshift` for RHEL workers.
{: note}


## Prerequisites
{: #ocs-storage-vpc}


- [Install](/docs/openshift?topic=openshift-cli-install) or update the CLI.
- Create a [VPC cluster](/docs/openshift?topic=openshift-clusters) with at least 3 worker nodes.
    - For high availability, create a cluster with at least one worker node per zone across three zones. 
    - Each worker node must have a minimum of 16 CPUs and 64 GB RAM. For cluster versions earlier than 4.16, make sure each of your subnets have a public gateway attached.
    - Note: You can deploy OpenShift Data Foundation on 3 worker nodes of 16 CPUs and 32 GB RAM, but you must taint your worker nodes to run only ODF pods. You can't run any additional app workloads or system pods on your ODF nodes when you use this setup.


### Understanding `flexibleScaling` behavior
{: #odf-flexible-scaling}

Starting in OpenShift Data Foundation 4.21, `flexibleScaling` is automatically enabled for single-zone clusters and deployments with fewer than three availability zones if the `autoDetectFlexibleScaling` parameter is enabled, which is the default. Flexible scaling allows storage clusters to scale more granularly instead of requiring scaling operations in multiples of three.

Granular expansion
:   Scale storage by adding a single worker node or one or more OSDs, instead of scaling only in three-unit increments.

Deployment behavior
:   Flexible scaling is typically used for internal-attached storage deployments with fewer than three failure domains or availability zones. In single-zone clusters, the failure domain is set to host, and the specified numOfOsd value is provisioned directly. For example, setting `numOfOsd` to 1 creates 1 OSD.

Static configuration
:   Flexible scaling behavior is determined during the initial deployment and cannot be enabled or disabled afterward.

For initial deployment in single-zone clusters, specifying at least 3 OSDs is recommended to ensure adequate resiliency and alignment with supported configuration guidelines.
{: note}

In multi-zone clusters, the failure domain is set to zone, and OSDs are provisioned in multiples of three to maintain data replication and high availability across zones. For example, setting `numOfOsd` to 1 results in the creation of 3 OSDs distributed across zones.


### Optional: Disable the default operators
{: #odf-private}


**Private-only clusters**: In private-only clusters, you must manually disable the default operators in `openshift-marketplace` with the following command for ODF to work properly.

```sh
oc patch OperatorHub cluster --type json -p '[{"op": "add", "path": "/spec/disableAllDefaultSources", "value": true}]'
```
{: pre}


### Optional: Setting up an {{site.data.keyword.cos_full_notm}} service instance
{: #odf-create-cos}


Complete the following steps to create an {{site.data.keyword.cos_full_notm}} instance which you can use as the default backing store in your ODF deployment. If you don't want to set up {{site.data.keyword.cos_full_notm}}, you can skip this step and [install the add-on](/docs/openshift?topic=openshift-deploy-odf-vpc&interface=cli#install-odf-cli-vpc).
{: shortdesc}

If you want to set up {{site.data.keyword.cos_full_notm}} as the default backing store in your storage cluster, create an instance of {{site.data.keyword.cos_full_notm}}. Then, create a set of HMAC credentials and a Kubernetes secret that uses your {{site.data.keyword.cos_short}} HMAC credentials. If you don't specify {{site.data.keyword.cos_full_notm}} credentials during installation, then the default backing store in your storage cluster is created by using the PVs in your cluster. You can set up additional backing stores after deploying ODF, but you can't change the default backing store.


[Access your {{site.data.keyword.redhat_openshift_notm}} cluster](/docs/openshift?topic=openshift-access_cluster).

1. Create an `openshift-storage` namespace in your cluster. The driver pods are deployed to this namespace. Copy the following YAML and save it as `os-namespace.yaml` on your local machine.
    ```yaml
    apiVersion: v1
    kind: Namespace
    metadata:
      labels:
        openshift.io/cluster-monitoring: "true"
      name: openshift-storage
    ```
    {: codeblock}

1. Create the `openshift-storage` namespace by using the YAML file that you saved.
    ```sh
    oc create -f os-namespace.yaml
    ```
    {: pre}

1. Verify that the namespace is created.
    ```sh
    oc get namespaces | grep storage
    ```
    {: pre}

1. Create an {{site.data.keyword.cos_full_notm}} service instance.
    ```sh
    ibmcloud resource service-instance-create noobaa-store cloud-object-storage standard global
    ```
    {: pre}

1. Create HMAC credentials. Make a note of your credentials.
    ```sh
    ibmcloud resource service-key-create cos-cred-rw Writer --instance-name noobaa-store --parameters '{"HMAC": true}'
    ```
    {: pre}

1. Create the Kubernetes secret named `ibm-cloud-cos-creds` in the `openshift-storage` namespace that uses your {{site.data.keyword.cos_short}} HMAC credentials. When you run the command, specify your {{site.data.keyword.cos_short}} HMAC access key ID and secret access key. Note that your secret must be named `ibm-cloud-cos-creds`.
    ```sh
    oc -n 'openshift-storage' create secret generic 'ibm-cloud-cos-creds' --type=Opaque --from-literal=IBM_COS_ACCESS_KEY_ID=<access_key_id> --from-literal=IBM_COS_SECRET_ACCESS_KEY=<secret_access_key>
    ```
    {: pre}

1. Verify that your secret is created.
    ```sh
    oc get secrets -A | grep cos
    ```
    {: pre}

### Optional: Setting up encryption by using {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}}
{: #odf-create-hscrypto-vpc}


If you want to set up encryption, create an instance of {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}}. Then, create a root key, and a Kubernetes secret that uses your {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} credentials.

IBM Cloud is changing dedicated key management services from Hyper Protect Crypto Services to Key Protect Dedicated.
{: note}

Your API key for {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} must have the following minimum required permissions:
:   `Reader`
:   `Reader Plus`

If you are using cluster wide encryption and storage class encryption, your API key must have the following required permissions:
:   `Reader`
:   `Reader Plus`
:   `Writer` 

1. Create an [{{site.data.keyword.hscrypto}}](/docs/hs-crypto?topic=hs-crypto-provision&interface=ui) or [{{site.data.keyword.keymanagementserviceshort}}](/docs/key-protect?topic=key-protect-provision) service instance.

1. Create a root key.
    - [{{site.data.keyword.hscrypto}}](/docs/hs-crypto?topic=hs-crypto-create-root-keys&interface=ui).
    - [{{site.data.keyword.keymanagementserviceshort}}](/docs/key-protect?topic=key-protect-create-root-keys&interface=ui).

1. After creating your instance and root key, make a note of your {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} instance name, instance ID, root key ID, and public endpoint.

1. Create a [service ID](/docs/iam?topic=iam-serviceids), [API key](/docs/iam?topic=iam-serviceidapikeys), and [access policy](/docs/iam?topic=iam-assign-access-resources) that allows access to either {{site.data.keyword.hscrypto}} and {{site.data.keyword.openshiftshort}} or {{site.data.keyword.keymanagementserviceshort}} and {{site.data.keyword.openshiftshort}}. Make a note of the API that you create.

1. **Private clusters**: Create a virtual private endpoint gateway that allows access to your KMS instance. Make sure to bind at least 1 IP address from each subnet in your VPC to the VPE.
    - [{{site.data.keyword.hscrypto}}](/docs/hs-crypto?topic=hs-crypto-virtual-private-endpoints-for-vpc&interface=cli#vpe-gateway-configure-for-hpcs).
    - [{{site.data.keyword.keymanagementserviceshort}}](/docs/vpc?topic=vpc-ordering-endpoint-gateway&interface=ui#vpe-creating-ui).

[Access your {{site.data.keyword.redhat_openshift_notm}} cluster](/docs/openshift?topic=openshift-access_cluster).

1. List your namespaces to determine whether you have an `openshift-storage` namespace. If you don't have an `openshift-storage` namespace, create it.
    ```sh
    oc get namespaces | grep openshift-storage
    ```
    {: pre}

    1. Create an `openshift-storage` namespace in your cluster. The driver pods are deployed to this namespace. Copy the following YAML and save it as `os-namespace.yaml` on your local machine.
        ```yaml
        apiVersion: v1
        kind: Namespace
        metadata:
          labels:
            openshift.io/cluster-monitoring: "true"
          name: openshift-storage
        ```
        {: codeblock}

    1. Create the `openshift-storage` namespace by using the YAML file that you saved.
        ```sh
        oc create -f os-namespace.yaml
        ```
        {: pre}

    1. Verify that the namespace is created.
        ```sh
        oc get namespaces | grep storage
        ```
        {: pre}
        
1. Encode both the ID of your root key and the API key of the service ID that you created to base64.
    ```sh
    printf "ROOT-KEY-ID" | base64
    ```
    {: pre}
    
    ```sh
    printf "SERVICE-ID-API-KEY" | base64
    ```
    {: pre}

1. Create the Kubernetes secret in the `openshift-storage` namespace that uses your {{site.data.keyword.hscrypto}} credentials. 
    1. Save the following secret as a YAML file called `ibm-hpcs-secret.yaml`.
        ```yaml
        apiVersion: v1
        data:
          IBM_KP_CUSTOMER_ROOT_KEY: 111aaa111aaa111aaa111aaa111aaa111aaa111aaa11 # your base64 encoded root key ID
          IBM_KP_SERVICE_API_KEY: 111aaa111aaa111aaa111aaa111aaa111aaa111aaa11 # your base64 encoded API
        kind: Secret
        metadata:
          name: ibm-hpcs-secret
          namespace: openshift-storage
        type: Opaque
        ```
        {: codeblock}
    
    1. Create the secret in your cluster.
        ```sh
        oc apply -f ibm-hpcs-secret.yaml
        ```
        {: pre}

1. Verify that your secret is created.
    ```sh
    oc get secrets -A | grep ibm-hpcs-secret
    ```
    {: pre}

## Installing the OpenShift Data Foundation add-on from the console
{: #install-odf-console-vpc}
{: ui}

To install ODF in your cluster, complete the following steps.
{: shortdesc}

Before you enable the add-on, review the [change log](/docs/openshift?topic=openshift-cl-add-ons-openshift-data-foundation) for the latest version information. Also, [review the parameter reference](/docs/openshift?topic=openshift-openshift_storage_parameters) to understand the installation options.
{: important}


1. From the [console](https://cloud.ibm.com/containers/cluster-management/clusters){: external}, select the cluster where you want to install the add-on.
1. On the OpenShift Data Foundation card, click **Install**. The **Install ODF** panel opens.
1. In the **Install ODF** panel, enter the configuration parameters that you want to use for your ODF deployment.


Billing type
:   **Essentials** or **Advanced** as your billing plan. For more information about billing type, see [Feature support by billing type](/docs/openshift?topic=openshift-ocs-storage-prep&interface=cli#odf-essentials-vs-advanced).

Storage class
:   Enter the storage class you want to use.
    - For VPC clusters that use **Virtual machines**, select **Remote provisioning** to dynamically provision volumes for ODF by using the {{site.data.keyword.block_storage_is_short}}.
    - For VPC clusters that use **{{site.data.keyword.bm_is_short}} worker nodes**, select **Local Storage**. If you want to automatically discover the available storage devices on your worker nodes and use them in ODF, select **Local disk discovery**.

OSD storage class name
:   Enter the name of the storage class that you want to use to provision storage volumes.
    - For VPC clusters with **{{site.data.keyword.bm_is_short}} worker nodes**, select `localblock`.
    - For multizone clusters, use a storage class with the `VolumeBindingMode` of `WaitForFirstConsumer`.
    - For a list of storage classes, see the [Storage Class Reference](/docs/openshift?topic=openshift-storage-block-vpc-sc-ref).

OSD pod size
:   Enter the size of the volume that you want to provision. Enter at least 512Gi.

Worker nodes
:   Enter the node names of the worker nodes where you want to deploy ODF. You must enter at least 3 worker node names. To find your node names, run the **`oc get nodes`** command in your cluster. Node names must be comma-separated with no spaces between names. For example: `10.240.0.24,10.240.0.26,10.240.0.25`. Leave this field blank to deploy ODF on all worker nodes.

Number of OSD disks required
:   Enter the number of OSD disks (app storage) to provision on each worker node.

Resource profile
:   Select a resource profile based on the available resources in your cluster and the workload requirements. The default resource profile is `balanced`.
    - `lean`: Requires 24 CPUs and 72 GiB memory.
    - `balanced`: Requires 30 CPUs and 72 GiB memory.
    - `performance`: Requires 45 CPUs and 96 GiB memory.
    - `high-capacity`: Requires 48 CPUs and 96 GiB memory. This profile is available starting with ODF 4.22. It configures ODF for high-capacity workloads, with OSD resource requests of 2 CPUs and 24 GiB memory per OSD. This profile also enables the Ceph block pool bulk option by default.

Advanced
:   Use the settings in the **Advanced** section to configure additional ODF features.
    - **Enable PG Bulk**: Enable this option to configure the Ceph block pool bulk parameter. When enabled, the Ceph Placement Group (PG) autoscaler can increase the number of placement groups as needed to support pools that are expected to handle large data volumes and heavy workloads. The default value for `pgBulk` is `false`.
    - **Enable Host Networking**: Enable or disable host networking for ODF. When enabled, ODF uses the host network for its components. Changing this setting on a running cluster triggers the operator to automatically fail over all Ceph monitors (MONs) to apply the updated network settings. The default value for `hostNetwork` is `false`.

Enable cluster encryption
:   Select this option if you want to encrypt the OSD volumes (cluster wide encryption) used by the ODF system pods.

Enable volume encryption
:   Select this option if you want to enable encryption for the application volumes (app storage).
    - In the **Instance name** field, enter a unique name for your {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} instance. 
    - In the **Instance type** field, enter the type of encryption instance. 
    - In the **Instance ID** field, enter your {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} instance ID. For example: `d11a1a43-aa0a-40a3-aaa9-5aaa63147aaa`.
    - In the **Secret name** field, enter the name of the secret that you created using your {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} credentials. For example: `ibm-hpcs-secret`.
    - In the **Base URL** field, enter the public endpoint of your {{site.data.keyword.hscrypto}} or {{site.data.keyword.keymanagementserviceshort}} instance. For example: `https://api.eu-gb.hs-crypto.cloud.ibm.com:8389`.
    - In the **Token URL** field, enter `https://iam.cloud.ibm.com/identity/token`.


1. After you enter the parameters that you want to use, click **Install**

1. Wait a few minutes for the add-on deployment to complete. When the deployment is complete, the add-on status is `Normal - Addon Ready`.

1. Verify your installation. [Access your {{site.data.keyword.redhat_openshift_notm}} cluster](/docs/openshift?topic=openshift-access_cluster).

1. Run the following command to verify the ODF pods are running.

    ```sh
    oc get pods -n openshift-storage
    ```
    {: pre}

Next steps
:   [Deploy an app that uses ODF](/docs/openshift?topic=openshift-odf-deploy-app).
    

## Installing the add-on from the CLI
{: #install-odf-cli-vpc}
{: cli}


You can install the add-on by using the [`ibmcloud oc cluster addon enable` command](/docs/openshift?topic=openshift-kubernetes-service-cli#cluster-addon-enable-openshift-data-foundation-cli).
{: shortdesc}

1. Review the [VPC parameter reference](/docs/openshift?topic=openshift-openshift_storage_parameters). When you enable the add-on, you can override the default values by specifying the `--param "key=value"` option for each parameter that you want to override.

1. [Access your {{site.data.keyword.redhat_openshift_notm}} cluster](/docs/openshift?topic=openshift-access_cluster).

1. List the `openshift-data-foundation` add-on versions. Make a note of the default version and determine the version that you want to install.
    ```sh
    ibmcloud ks cluster addon versions
    ```
    {: pre}

1. Before you enable the add-on, review the [change log](/docs/openshift?topic=openshift-cl-add-ons-openshift-data-foundation) for the latest version information. Note that the add-on supports `n+1` cluster versions. For example, you can deploy version `4.10.0` of the add-on to an OCP `4.9` or `4.11` cluster. If you have a cluster version other than the default, you must specify the `--version` option when you enable the add-on.

1. Review the add-on options. 

    ```sh
    ibmcloud oc cluster addon options --addon openshift-data-foundation --version 4.22.0
    ```
    {: pre}

    For the best performance, it's recommended to include the `resourceProfile` option specified as `performance`. This option helps obtain enhanced performance levels based on the availability of resources during deployment. For more information on the `resourceProfile` option, see [Performance profiles](https://docs.redhat.com/documentation/red_hat_openshift_data_foundation/4.15/html/4.15_release_notes/new_features#performance_profiles){: external} in the Red Hat OpenShift ODF documentation
    {: tip}

    Example add-on options for version 4.22.0
    ```sh
    Add-on Options
    Option                            Default Value
    osdStorageClassName               ibmc-vpc-block-metro-10iops-tier
    ocsUpgrade                        false
    billingType                       advanced
    autoDetectFlexibleScaling         true
    autoDiscoverDevices               false
    hpcsBaseUrl                       <Please provide the KMS Base (public) URL>
    taintNodes                        false
    enableNFS                         false
    resourceProfile                   performance
    useCephRBDAsDefaultStorageClass   false
    clusterEncryption                 false
    hpcsEncryption                    false
    hpcsSecretName                    <Please provide the KMS secret name>
    encryptionInTransit               false
    disableNoobaaLB                   false
    osdSize                           512Gi
    numOfOsd                          1
    ignoreNoobaa                      true
    addSingleReplicaPool              false
    prepareForDisasterRecovery        false
    workerPool                        -
    odfDeploy                         true
    osdDevicePaths                    <Please provide IDs of the disks to be used for OSD pods if using local disks or standard classic cluster>
    workerNodes                       all
    hpcsServiceName                   <Please provide the KMS Service instance name>
    hpcsInstanceId                    <Please provide the KMS Service instance ID>
    hpcsTokenUrl                      <Please provide the KMS token URL>
    ```
    {: screen}

1. Enable the `openshift-data-foundation` add-on. If you want to override any of the default parameters, specify the `--param "key=value"` option for each parameter you want to override. If you don't want to create your storage cluster when you enable the add-on, you can enable the add-on first, then create your storage cluster later by creating a CRD.

    Example command to deploy the add-on with the default storage cluster settings, the `performance` resource profile, and encryption with {{site.data.keyword.hscrypto}} enabled.
    ```sh
    ibmcloud oc cluster addon enable openshift-data-foundation -c CLUSTER_NAME --version 4.22.0 --param "odfDeploy=true" --param "resourceProfile=performance" --param "autoDetectFlexibleScaling=true" --param "hpcsTokenUrl=https://iam.cloud.ibm.com/identity/token" --param "hpcsEncryption=true" --param "hpcsBaseUrl=HPCS_INSTANCE_PUBLIC_ENDPOINT" --param "hpcsInstanceId=HPCS_INSTANCE_ID" --param "hpcsServiceName=HPCS_INSTANCE_NAME" --param "hpcsSecretName=HPCS_SECRET_NAME"
    ```
    {: pre}

    Example command for deploying the ODF add-on only.
    
    ```sh
    ibmcloud oc cluster addon enable openshift-data-foundation -c CLUSTER_NAME --version VERSION --param "odfDeploy=false"
    ```
    {: pre}

    Example command for deploying the ODF and creating a storage cluster with the default configuration parameters.
    
    ```sh
    ibmcloud oc cluster addon enable openshift-data-foundation -c CLUSTER_NAME --version VERSION
    ```
    {: pre}

    Example command for deploying the ODF and creating a storage cluster while overriding the `osdSize` parameter.
    
    ```sh
    ibmcloud oc cluster addon enable openshift-data-foundation -c CLUSTER_NAME --version VERSION --param "osdSize=500Gi"
    ```
    {: pre}

1. Verify the add-on is in a `Ready` state.

    ```sh
    oc get storagecluster -n openshift-storage
    ```
    {: pre}

    Example output:

    ```sh
    NAME                 AGE   PHASE   EXTERNAL   CREATED AT             VERSION
    ocs-storagecluster   53m   Ready              2023-03-10T12:20:52Z   4.11.0
    ```
    {: screen}


1. Verify that the `ibm-ocs-operator-controller-manager-*****` pod is running in the `kube-system` namespace.

    ```sh
    oc get pods -A | grep ibm-ocs-operator-controller-manager
    ```
    {: pre}

1. If you enabled the add-on with `odfDeploy` set to `false`, follow the steps to [create an ODF custom resource](/docs/openshift?topic=openshift-deploy-odf-vpc&interface=cli#ocs-vpc-deploy-crd).

## Installing the add-on from Terraform
{: #install-odf-terraform-vpc}
{: terraform}


* [Install the Terraform CLI and the {{site.data.keyword.cloud_notm}} Provider plug-in](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-setup_cli#tf_installation).
* Make sure that you have an {{site.data.keyword.cloud_notm}} [API key](/docs/iam?topic=iam-userapikey&interface=ui#create_user_key). 

1. Create a Terraform provider file. Save the file in your Terraform directory. For more information, see the [Terraform IBM Cloud Provider documentation](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs){: external}. 

    Example Terraform provider file. 

    ```terraform
    terraform {
    required_providers {
        ibm = {
        source = "IBM-Cloud/ibm"
        version = "1.53.0"
        }
    }
    }

    provider "ibm" {
    region = "us-south"
    ibmcloud_api_key = "<api-key>"
    }
    ```
    {: pre}

1. Create a Terraform configuration file for the ODF add-on. Save the file in your Terraform directory.

    Example configuration file.
    ```terraform
    ibmcloud_api_key = "" # Enter your API Key
    cluster = "" # Enter the Cluster ID
    region = "us-south" # Enter the region

    # For add-on deployment
    odfVersion = "4.22.0"

    # For CRD Creation and Management
    autoDetectFlexibleScaling = "true"
    autoDiscoverDevices = "false"
    billingType = "advanced"
    clusterEncryption = "false"
    hpcsBaseUrl = null
    hpcsEncryption = "false"
    hpcsInstanceId = null
    hpcsSecretName = null
    hpcsServiceName = null
    hpcsTokenUrl = null
    ignoreNoobaa = "false"
    numOfOsd = "1"
    ocsUpgrade = "false"
    osdDevicePaths = null
    osdSize = "250Gi"
    osdStorageClassName = "ibmc-vpc-block-metro-10iops-tier"
    workerNodes = null
    ```
    {: pre}

3. In the CLI, navigate to your Terraform directory.
    ```sh
    cd <terraform_directory>
    ```
    {: pre}

4. Run the commands to initialize and plan your Terraform actions. Review the plan output to make sure the correct actions are performed. 

    ```sh
    terraform init
    ```
    {: pre}

    ```sh
    terraform plan
    ```
    {: pre}

5. Apply the Terraform files to create the cluster. Then, navigate to the IBM Cloud console to check that the cluster is provisioning.
    ```sh
    terraform apply
    ```
    {: pre}


## Creating your ODF custom resource
{: #ocs-vpc-deploy-crd}
{: cli}

To create an ODF storage cluster in your VPC cluster by using dynamic provisioning for your storage volumes, you can create a custom resource to specify storage device details.
{: shortdesc}

If you want to use an {{site.data.keyword.cos_full_notm}} service instance as your default backing store, make sure that you [created the service instance](#odf-create-cos), and created the Kubernetes secret in your cluster. When you create the ODF CRD in your cluster, ODF looks for a secret named `ibm-cloud-cos-creds` to set up the default backing store that uses your {{site.data.keyword.cos_short}} HMAC credentials.
{: note}

1. Create a custom resource definition called `OcsCluster`. Save one of the following custom resource definition files on your local machine and edit it to include the name of your storage class that you created earlier as the `monStorageClassName` and `osdStorageClassName` parameters. For more information about the `OcsCluster` parameters, see the [parameter reference](/docs/openshift?topic=openshift-openshift_storage_parameters).

    Example custom resource definition for installing ODF on all worker nodes on a 4.22 cluster.

    ```yaml
    apiVersion: ocs.ibm.io/v1
    kind: OcsCluster
    metadata:
      name: ocscluster-vpc # Kubernetes resource names can't contain capital letters or special characters. Enter a name for your resource that uses only lowercase letters, numbers, `-` or `.`
    spec:
      osdStorageClassName: <osdStorageClassName> # Specify an ODF storage class with a waitForFirstConsumer volume binding mode
      osdSize: <osdSize> # The OSD size is the total storage capacity of your OCS storage cluster. Use at least 250Gi OSDs for production workloads.
      numOfOsd: 1
      autoDetectFlexibleScaling: true
      advanced:
        hostNetwork: false
        pgBulk: false
      billingType: advanced
      ocsUpgrade: false
    ```
    {: codeblock}

    Example custom resource definition for installing ODF only on specified worker nodes on a 4.22 cluster.

    ```yaml
    apiVersion: ocs.ibm.io/v1
    kind: OcsCluster
    metadata:
      name: ocscluster-vpc # Kubernetes resource names can't contain capital letters or special characters. Enter a name for your resource that uses only lowercase letters, numbers, `-` or `.`
    spec:
      osdStorageClassName: <osdStorageClassName> # Specify an ODF storage class with a waitForFirstConsumer volume binding mode
      osdSize: <osdSize> # The OSD size is the total storage capacity of your OCS storage cluster. Use at least 250Gi OSDs for production workloads.
      numOfOsd: 1
      autoDetectFlexibleScaling: true
      advanced:
        hostNetwork: false
        pgBulk: false
      billingType: advanced
      ocsUpgrade: false
      workerNodes: # Specify the private IP addresses of the worker nodes where you want to install OCS.
        - <workerNodes> # To get a list worker nodes, run `oc get nodes`.
        - <workerNodes>
        - <workerNodes>
    ```
    {: codeblock}


2. Save the file and create the `OcsCluster` custom resource to your cluster.

    ```sh
    oc create -f <ocs-cluster-filename>.yaml
    ```
    {: pre}

3. Verify that your `OcsCluster` is running.

    ```sh
    oc describe ocscluster ocscluster-vpc
    ```
    {: pre}

    Example output

    ```yaml
    Name:         ocscluster-vpc
    Namespace:    
    Labels:       <none>
    Annotations:  <none>
    API Version:  ocs.ibm.io/v1
    Kind:         OcsCluster
    Metadata:
        Creation Timestamp:  2021-03-23T20:56:51Z
    Finalizers:
      finalizer.ocs.ibm.io
    Generation:  1
    Managed Fields:
      API Version:  ocs.ibm.io/v1
      Fields Type:  FieldsV1
      fieldsV1:
        f:spec:
          .:
          f:billingType:
          f:monSize:
          f:monStorageClassName:
          f:numOfOsd:
          f:ocsUpgrade:
          f:osdSize:
          f:osdStorageClassName:
      Manager:      oc
      Operation:    Update
      Time:         2021-03-23T20:56:51Z
      API Version:  ocs.ibm.io/v1
      Fields Type:  FieldsV1
      fieldsV1:
        f:metadata:
          f:finalizers:
            .:
            v:"finalizer.ocs.ibm.io":
        f:status:
          .:
          f:storageClusterStatus:
      Manager:         manager
      Operation:       Update
      Time:            2021-04-09T23:12:02Z
    Resource Version:  11372332
    Self Link:         /apis/ocs.ibm.io/v1/ocsclusters/ocscluster-vpc
    UID:               aa11a1a1-111f-aace-afac-1fa1afe1111a
    Spec:
      Billing Type:            hourly
      Mon Size:                20Gi
      Mon Storage Class Name:  ibmc-vpc-block-10iops-tier
      Num Of Osd:              1
      Ocs Upgrade:             false
      Osd Size:                250Gi
      Osd Storage Class Name:  ibmc-vpc-block-10iops-tier
    Status:
      Storage Cluster Status:  
    Events:                    <none>
    ```
    {: codeblock}



4. [Deploy an app that uses ODF](/docs/openshift?topic=openshift-odf-deploy-app).

## Scaling ODF
{: #odf-scaling}

You can scale your ODF configuration by increasing the `numOfOsd` setting. When you increase the number of OSDs, ODF provisions that number of disks of the same `osdSize` capacity in GB in each of the worker nodes in your ODF cluster. However, the total storage that is available to your applications is equal to the `osdSize` multiplied by the `numOfOsd`.
{: shortdesc}


| Number of worker nodes | Initial `osdSize` | `numOfOsd` | Storage capacity available to applications | Total storage of provisioned disks |
| --- | --- | --- | --- | --- |
| 3 | 250Gi | 1 | 250Gi | 750Gi |
| 3 | 250Gi | 2 | 500Gi | 1500Gi |
| 3 | 250Gi | 3 | 750Gi | 2250Gi |
| 3 | 250Gi | 4 | 1000Gi | 3000Gi |
{: caption="OpenShift Data Foundation scaling." caption-side="bottom"}


### Scaling by increasing the `numOfOsd`
{: #odf-vpc-scaling-osd}

[Access your {{site.data.keyword.redhat_openshift_notm}} cluster](/docs/openshift?topic=openshift-access_cluster).

1. Get the name of your `OcsCluster` custom resource.

    ```sh
    oc get ocscluster
    ```
    {: pre}

1. Save your `OcsCluster` custom resource YAML file to your local machine as `ocscluster.yaml`.

    ```sh
    oc get ocscluster ocscluster-vpc -o yaml
    ```
    {: pre}

1. Increase the `numOfOsd` parameter and reapply the `ocscluster` CRD to your cluster.

    ```sh
    oc apply -f ocscluster.yaml
    ```
    {: pre}

1. Verify that the additional OSDs are created.

    ```sh
    oc get pv
    ```
    {: pre}

### Changing the resource profile after installation
{: #odf-vpc-change-resource-profile}

You can change the ODF resource profile by updating the `resourceProfile` parameter in the `OcsCluster` custom resource. For descriptions of the available profiles, see the [parameter reference](/docs/openshift?topic=openshift-openshift_storage_parameters).
{: shortdesc}

To apply the `high-capacity` resource profile, your cluster must have at least 48 CPU cores and 96 GiB memory. Actual resource requirements depend on your cluster configuration and workload. Make sure that sufficient resources are available before you select this profile. If the cluster does not meet the requirements, the profile is not applied until sufficient resources become available.
{: important}

[Access your {{site.data.keyword.redhat_openshift_notm}} cluster](/docs/openshift?topic=openshift-access_cluster).

1. Get the name of your `OcsCluster` custom resource.

    ```sh
    oc get ocscluster
    ```
    {: pre}

1. Save your `OcsCluster` custom resource YAML file to your local machine as `ocscluster.yaml`.

    ```sh
    oc get ocscluster ocscluster-vpc -o yaml > ocscluster.yaml
    ```
    {: pre}

1. In `ocscluster.yaml`, update the `spec.resourceProfile` value. For example, to select the `high-capacity` profile, set the following value.

    ```yaml
    spec:
      resourceProfile: high-capacity
    ```

1. Reapply the `ocscluster` CRD to your cluster.

    ```sh
    oc apply -f ocscluster.yaml
    ```
    {: pre}

1. Verify the configuration. In the output, confirm that the `resourceProfile` value in the `OcsCluster` custom resource is the profile that you selected.

    ```sh
    oc get ocscluster -o yaml
    oc get storagecluster -n openshift-storage -o yaml
    ```
    {: pre}

When you select the `high-capacity` profile, the ODF add-on maps it to the `performance` profile in the `StorageCluster` resource. This mapping is expected. To verify the profile that you selected, check the `OcsCluster` custom resource. Also, `pgBulk` is automatically enabled and can't be disabled.
{: note}


### Expanding ODF by adding worker nodes to your VPC cluster
{: #odf-vpc-add-worker-nodes}

To increase the storage capacity in your storage cluster, add compatible worker nodes to your cluster.
{: shortdesc}





1. Expand the worker pool of the cluster that is used for OCS by [adding worker nodes](/docs/openshift?topic=openshift-add-workers-vpc). Ensure that your worker nodes meet the [requirements for ODF](/docs/openshift?topic=openshift-ocs-storage-prep). If you deployed ODF on all the worker nodes in your cluster, the ODF drivers are installed on the new worker nodes when they are added to your cluster.
2. If you deployed ODF on a subset of worker nodes in your cluster by specifying the private `<workerNodes>` parameters in your `OcsCluster` custom resource, you can add the node name of the new worker nodes to your ODF deployment by editing the custom resource definition.

    ```sh
    oc edit ocscluster ocscluster-vpc
    ```
    {: pre}

3. Save the `OcsCluster` custom resource file to reapply it to your cluster.


## Limitations
{: #ocs-limitations}

Review the following limitations for deploying ODF.

**Kubernetes resource ID character limit:** Kubernetes PVC names must be fewer than 63 characters. If you deploy ODF in a multizone VPC cluster and create your ODF storage cluster by using a metro `retain` storage class such as `ibmc-vpc-block-metro-retain-10iops-tier`, the corresponding ODF device set that is created by using this storage class fails. For more information see [ODF device set creation fails because of the Kubernetes character limitation](/docs/openshift?topic=openshift-ts-ocs-roks-debug).

## Storage class reference
{: #ocs-reference-section}

[ODF storage class reference](/docs/openshift?topic=openshift-ocs-sc-ref)
