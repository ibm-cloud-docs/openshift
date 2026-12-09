---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-09"

keywords: confidential containers

subcollection: openshift

---


{{site.data.keyword.attribute-definition-list}}

This is an experimental feature that is available for evaluation and testing purposes and might change without notice.
{: experimental}


# Creating confidential containers with peer pods
{: #confidential-containers}

Learn how to install and use confidential containers with peer pods in a {{site.data.keyword.openshiftlong_notm}} cluster. Confidential containers use the OpenShift sandboxed containers operator and the `kata-remote` runtime class to run each pod in a separate Intel TDX virtual server instance (VSI).
{: shortdesc}

This topic covers confidential containers with Intel TDX, which use the `kata-remote` runtime class. If you want pod VM isolation on bare metal workers without TDX or hardware-verified attestation, see [Choosing how to run sandboxed containers](/docs/openshift?topic=openshift-sandboxed-containers-overview).
{: note}


## What are confidential containers?
{: #what-is-it?}

A confidential container provides a secure runtime environment for sensitive workloads, but allows you to continue to work within existing workflows.

The IBM Cloud implementation of confidential containers leverages peer pods to extend the functionality of Red Hat OpenShift pods into a separate VSI from the worker node. This extension creates a trusted execution environment beyond traditional Kubernetes and OpenShift. 

Learn more:
- Review the [reasons](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.10/html/deploying_openshift_sandboxed_containers/about-osc#osc-features_about-osc) you might use confidential containers.
- Check out the [FAQ](/docs/openshift?topic=openshift-faqs#conf-cont-cost) for confidential containers.


![Confidential containers architecture](images/confidential-containers-arch.drawio.svg "Confidential containers architecture"){: caption="Confidential containers architecture" caption-side="bottom"}


## Prerequisites
{: #prerequisites}

- When you create or choose which {{site.data.keyword.openshiftlong_notm}} cluster to use, the cluster must meet the following requirements:
    - The cluster must be in a [region that supports TDX Virtual Server Instances (VSIs)](/docs/vpc?topic=vpc-about-confidential-computing-vpc).
    - The cluster must have a public interface or you can connect to its environment through a VPN.
    - To permit the cluster to talk to any VSI created with confidential containers, a [security group must be created](/docs/openshift?topic=openshift-vpc-security-group-manage) that is named `kube-CLUSTER_ID` for the cluster.

- If necessary, enable [OperatorHub](https://cloud.ibm.com/docs/openshift?topic=openshift-operators). Sometimes OperatorHub is disabled in a cluster for security reasons.


## Step 1: Install the operator
{: #install-operator}

Install the OpenShift Sandboxed Containers Operator to manage the lifecycle of confidential containers in clusters.

1. Open the [cluster dashboard](https://cloud.ibm.com/containers/cluster-management/clusters).

1. Click **OpenShift web console** > **Operators** > **OperatorHub**.

1. Search for `OpenShift sandboxed containers Operator` and click the tile.

1. Click **Install** to get the supported and stable version of the OpenShift Sandboxed Containers Operator. Version 1.10.3 provided the initial support for confidential containers, and later versions remain supported. Install the latest operator version that supports your cluster's OpenShift version. Refer to Red Hat's [Operator Update Information Checker](https://access.redhat.com/labs/ocpouic/?operator=sandboxed-containers-operator) for supported OpenShift versions.

1. In the **Install Operator** window, you can keep the default selections and click **Install**.

1. Wait for the installation to complete. Click the **View installed Operators in Namespace openshift-sandboxed-containers-operator** link and wait for the status to be **Succeeded**. While you wait, you can complete the next step to set up the CLI.


## Step 2: Set up the CLI
{: #cli-setup}

Before you begin, you can either complete these steps to set up the CLI or you can use the [IBM Cloud shell](https://cloud.ibm.com/shell) to run commands.

1. Install the [IBM Cloud command line](/docs/openshift?topic=openshift-cli-install).

1. [Install the `ks` and the `oc` CLI tools](/docs/openshift?topic=openshift-cli-install).

1. Log in to the IBM Cloud CLI.

    ```sh
    ibmcloud login --apikey API_KEY -g RESOURCE_GROUP
    ```
    {: pre}

1. List the clusters in the account and copy the ID of the cluster you want to use for the next step.

    ```sh
    ibmcloud ks cluster ls
    ```
    {: pre}

1. Run the `config` command.

    ```sh
    ibmcloud ks cluster config --cluster CLUSTER_ID --admin --endpoint link
    ```
    {: pre}

    In your home directory, a `.kube` folder is created and information is stored for communicating with that cluster.

1. Confirm that the `oc` commands run properly by viewing the details of the worker nodes in the cluster.

    ```sh
    oc get nodes
    ```
    {: pre}

1. Set the namespace project so that you do not have to include the namespace in later commands.

    ```sh
    oc project openshift-sandboxed-containers-operator
    ```
    {: pre}

1. Optional: Explore the namespace.

    ```sh
    oc get all
    ```
    {: pre}

    For example, in the list of pods, the controller manager that is named `pod/controller-manager-<id>` manages the microservices within the operator.

1. [Install the `is` CLI tool](/docs/vpc?topic=vpc-set-up-environment).

## Step 3: Import the peer pod image
{: #peer-pod-image}

The OpenShift Sandboxed Containers Operator launches a special operating system inside the peer pod that must be imported into your IBM Cloud Account. This operating system is required to deploy a workload to a confidential container.

The peer pod image contains a full Red Hat Enterprise Linux (RHEL) 10 operating system with the software required to instantiate a container in a Confidential Virtual Machine (CVM).

All configurations and installed packages in the operating system remain the default Red Hat values. However, the IBM Cloud VSIs require `cloud init` to work. In the scripts, `cloud init` is prevented from being uninstalled when it is finished building the `podvm`, which is a key difference from its [source image](https://github.com/confidential-devhub/coco-podvm-scripts/tree/konflux-osc-dm-verity-image).
{: note}

Before you begin:

Validate version compatibility. The image is supported with OpenShift Sandboxed Containers Operator version 1.10.3 or later. Version 1.10.3 provided the initial support, so install the latest operator version that supports your cluster's OpenShift version. For the OpenShift versions that each operator release supports, refer to Red Hat's [Operator Update Information Checker](https://access.redhat.com/labs/ocpouic/?operator=sandboxed-containers-operator).

Choose the peer pod image to import. IBM publishes two images, and each has a text file that contains the file name of its current version.

| Image | SSH | Hardening | Text file with the current file name |
|---|---|---|---|
| Standard | Enabled, so that you can troubleshoot in test clusters. | Default | `https://podvm-image.s3.us-south.cloud-object-storage.appdomain.cloud/latest.txt` |
| Hardened | Disabled and masked. | Additional Kubernetes CIS compliance changes. | `https://podvm-image.s3.us-south.cloud-object-storage.appdomain.cloud/latest-hardened.txt` |
{: caption="Peer pod images" caption-side="bottom"}

Use the standard image in test clusters. Use the hardened image in production clusters.
{: tip}

To import the peer pod image:

1. Get the file name of the current image. For the hardened image, use `latest-hardened.txt` instead of `latest.txt`.{: cli}

    ```sh
    curl -s https://podvm-image.s3.us-south.cloud-object-storage.appdomain.cloud/latest.txt
    ```
    {: pre}

    The output is a file name such as `rhel10-podvm-20261123-19.qcow2`. The hardened file name includes `hardened`.

1. Run the [`image-create`](/docs/vpc?topic=vpc-vpc-reference#image-create) command. Replace `<IMAGE_NAME>` with a name for the image, in lowercase, and `<PODVM_FILE>` with the file name from the previous step.{: cli}

    ```sh
    ibmcloud is image-create <IMAGE_NAME> --file cos://us-south/podvm-image/<PODVM_FILE> --os-name red-10-amd64
    ```
    {: pre}

1. Open the text file for the image that you chose, `latest.txt` or `latest-hardened.txt`, in a browser and note the file name.{: ui}

1. Open the [compute images](https://cloud.ibm.com/infrastructure/compute/images).{: ui}

1. Click the **Create +** icon, choose a region with TDX-capable VSIs, and complete the required fields.{: ui}

    a. For **Image source**, select **Cloud Object Storage**.
    
    b. Select the **Locate by image file URL** tab and for the **Image URL**, enter `cos://us-south/podvm-image/` followed by the file name that you noted. For example, `cos://us-south/podvm-image/rhel10-podvm-20261123-19.qcow2`.

    c. For the **Operating system**, select **Red Hat Enterprise Linux** > **red-10-amd64**.

    d. Optional: To create another confidential container from the API with the same details later, click the **Get sample API call** button and copy the Curl command.

    e. Click **Create custom image**.

1. When the image is added to the [Images list](https://cloud.ibm.com/infrastructure/compute/images), click the image name and select the **IDs** tab. Then, note the **Image ID** to use later.{: ui}

1. Wait for the image's status to be **Available**.

    ```sh
    ibmcloud is image IMAGE_NAME 
    ```
    {: pre}
    {: cli}

1. Repeat these steps when a new version of the image is available.




## Step 4: Create an API key or trusted profile
{: #api-key-or-trusted-profile}

Confidential containers require a credential to instantiate the peer pod through `kata-remote` when a secure workload is launched. This credential must be either a valid API key or trusted profile with permissions to create a VSI in your account.

If you are testing out confidential containers, you can use an API key. If you are using Secrets Manager, you must set up a trusted profile.

-  **API Key** from the UI {: ui}

   1. From the IBM Cloud dashboard, click **Manage** > **Access (IAM)** > **API keys**.
   
   1. Click **Create**.

   2. Save this key securely because it cannot be retrieved from this page later.

- **API Key** from the CLI. {: cli}

    Run the following command, and save the output.

    ```sh
    ibmcloud iam api-key-create KEY_NAME
    ```
    {: pre}

- **Trusted Profile**

    1. Open the [trusted profiles dashboard](https://cloud.ibm.com/iam/trusted-profiles).

    2. [Create a trusted profile](/docs/openshift?topic=openshift-configure-trusted-profile) and grant the profile the necessary permissions to create virtual servers from OpenShift.

        a. Create a trusted profile.

            ```sh
            ibmcloud iam trusted-profile-create PROFILE_NAME [--description DESCRIPTION]
            ```
            {: pre}

        b. Allow the resources in `openshift-sandboxed-containers-operator` to use the trusted profile.

            ```sh
            ibmcloud iam trusted-profile-rule-create PROFILE_NAME_OR_ID --name RULE_NAME --type Profile-CR --conditions claim:namespace,operator:EQUALS,value:openshift-sandboxed-containers-operator --cr-type ROKS_SA
            ```
            {: pre}

        c. Allow access to the VPC Infrastructure Services (`is`) to create VSIs.

            ```sh
            ibmcloud iam trusted-profile-policy-create PROFILE_NAME_OR_ID --roles Editor,Writer --service-name is
            ```
            {: pre}

        d. Grant Viewer access to the resource group. This is required so that the Cloud API Adapter can create VSIs within the resource group.

            ```sh
            ibmcloud iam trusted-profile-policy-create PROFILE_NAME_OR_ID --roles Viewer --resource-type resource-group --resource RESOURCE_GROUP_ID
            ```
            {: pre}

        e. Grant Viewer access to the Kubernetes Service (`containers-kubernetes`). This is required so that the Cloud API Adapter can call the IKS API to look up the cluster security group at startup.

            ```sh
            ibmcloud iam trusted-profile-policy-create PROFILE_NAME_OR_ID --roles Viewer --service-name containers-kubernetes [--resource-group-id RESOURCE_GROUP_ID]
            ```
            {: pre}




## Step 5: Create an SSH key (Optional)
{: #ssh-key}

In test clusters, you might find it helpful to have an SSH key ready to troubleshoot why something isn't starting and to view logs. In production clusters, you might not want the SSH functionality enabled.

Only the standard peer pod image has SSH enabled. The hardened image disables and masks SSH, so an SSH key has no effect on it. For more information, see [Step 3: Import the peer pod image](#peer-pod-image).
{: note}

1. Click **Infrastructure** > **Compute** > **SSH Keys**.

1. Create an SSH key and note the **SSH key ID**.



## Step 6: Configure confidential containers
{: #configure-confidential-containers}

After the Operator is installed, create ConfigMaps to allow Kata to handle workloads in the IBM Cloud account.

In the following steps, you save each configuration as a YAML file, replace the values in angle brackets (`<` `>`) with your own values, and apply the file. Save the files in any directory.

1. Gather the following values.

    | Value | Where to find it |
    |---|---|
    | API key or trusted profile ID | The credential that you created in [Step 4](#api-key-or-trusted-profile). |
    | Peer pod image ID | The image ID that you noted in [Step 3](#peer-pod-image). |
    | SSH key ID | Optional. The SSH key ID from [Step 5](#ssh-key). |
    | VPC ID | Run `ibmcloud ks cluster get --cluster <cluster-name>`. The ID is in the `VPCs` line of the output. |
    | Resource group ID of the VPC | Run `ibmcloud is vpc <VPC_ID>`. The ID is in the `Resource group` section of the output. |
    | Security group ID | Run `ibmcloud ks security-group ls --cluster <cluster-name>`. Copy the ID of the security group that is attached to `Cluster`. |
    {: caption="Values for the peer pod configuration" caption-side="bottom"}

1. Create the feature gates ConfigMap. Save the following as `feature-gates.yaml`, and then apply it.

    ```yaml
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: osc-feature-gates
      namespace: openshift-sandboxed-containers-operator
    data:
      deploymentMode: "DaemonSetFallback" # or DaemonSet to force it
      confidential: "true"
      layeredImageDeployment: "false"
    ```
    {: codeblock}

    ```sh
    oc apply -f feature-gates.yaml
    ```
    {: pre}

1. Create the secret that holds your credential. Save the following as `peer-pods-secret.yaml`. Keep only the line for the credential that you use: delete the `IBMCLOUD_IAM_PROFILE_ID` line if you use an API key, or the `IBMCLOUD_API_KEY` line if you use a trusted profile. Then apply it.

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: peer-pods-secret
      namespace: openshift-sandboxed-containers-operator
    type: Opaque
    stringData:
      IBMCLOUD_API_KEY: "<API_KEY>"
      IBMCLOUD_IAM_PROFILE_ID: "<TRUSTED_PROFILE_ID>"
      IBMCLOUD_IAM_ENDPOINT: "https://iam.cloud.ibm.com/identity/token"
    ```
    {: codeblock}

    ```sh
    oc apply -f peer-pods-secret.yaml
    ```
    {: pre}

1. Create the peer pods ConfigMap. Save the following as `peer-pods-cm.yaml`. Delete the `IBMCLOUD_SSH_KEY_ID` line if you did not create an SSH key. Then apply it.

    ```yaml
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: peer-pods-cm
      namespace: openshift-sandboxed-containers-operator
    data:
      CLOUD_PROVIDER: "ibmcloud"
      IBMCLOUD_PODVM_IMAGE_ID: "<PODVM_IMAGE_ID>"
      IBMCLOUD_PODVM_INSTANCE_PROFILE_LIST: "bx3dc-2x10"
      IBMCLOUD_PODVM_INSTANCE_PROFILE_NAME: "bx3dc-2x10"
      IBMCLOUD_RESOURCE_GROUP_ID: "<RESOURCE_GROUP_ID>"
      IBMCLOUD_SSH_KEY_ID: "<SSH_KEY_ID>"
      IBMCLOUD_VPC_ID: "<VPC_ID>"
      IBMCLOUD_VPC_SG_ID: "<SECURITY_GROUP_ID>"
      CLOUD_CONFIG_VERIFY: "false"
      CRI_RUNTIME_ENDPOINT: "/run/cri-runtime/containerd.sock"
      ENABLE_CLOUD_PROVIDER_EXTERNAL_PLUGIN: "false"
      VXLAN_PORT: ""
      TUNNEL_TYPE: ""
      INITDATA: ""
      PEERPODS_LIMIT_PER_NODE: "10"
    ```
    {: codeblock}

    ```sh
    oc apply -f peer-pods-cm.yaml
    ```
    {: pre}

    The `PEERPODS_LIMIT_PER_NODE` setting controls the maximum number of peer pod VSIs that can be scheduled per worker node. The default value is `10`. You can increase this value based on your worker node capacity, but note that you are also constrained by Kubernetes pod limits (110 pods per node for a 16x64 worker) and available CPU resources on the worker node. Each peer pod consumes approximately 250m CPU and 120Mi memory on the worker node for the Kubernetes pod construct, even though the actual workload runs in a separate VSI. For more information, see the [FAQ](/docs/openshift?topic=openshift-faqs#conf-cont-peerpods-limit).
    {: note}

1. Create the `KataConfig`. Save the following as `kata-runtime-settings.yaml`, and then apply it.

    ```yaml
    apiVersion: kataconfiguration.openshift.io/v1
    kind: KataConfig
    metadata:
      name: kata-runtime-settings
      namespace: openshift-sandboxed-containers-operator
    spec:
      enablePeerPods: true
      logLevel: info
     #checkNodeEligibility: true
     #kataConfigPoolSelector:
     #  matchLabels:
     #    <label_key>: '<label_value>'
    ```
    {: codeblock}

    ```sh
    oc apply -f kata-runtime-settings.yaml
    ```
    {: pre}

1. As Kata is installed and the daemonsets are started, you can monitor the progress.

    - You can look in the **OperatorHub** `openshift-sandboxed-containers-operator` project to see that the KataConfig is in progress. 
    - You can run the following command to watch the labels update with the current state of the installation.

        ```sh
        oc get nodes --output yaml|egrep "kata-ds-rpm-install|ibm-cloud.kubernetes.io/worker-id"
        ```
        {: pre}

        Possible states:

        - `waiting_to_install`: The Kata installation is queued on the node.
        - `installing`: The Kata installation is in progress.
        - `installed`: Kata is installed successfully on the node.
        - `waiting_for_reboot`: The node must be rebooted to complete the installation or uninstallation.
        - `waiting_to_uninstall`: The Kata uninstallation is queued on the node.
        - `uninstalling`: The Kata uninstallation is in progress.
        - `uninstalled`: Kata is uninstalled successfully from the node.

1. When the labels are updated and in the `waiting_for_reboot` state, [reboot](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-reboot-cli) each worker node one at a time.

When you run `oc get nodes` and each worker node is in the `installed` state, the installation is complete.

### Monitoring and adjusting peer pods limits
{: #monitor-peerpods-limits}

After installation, you can monitor the peer pods capacity and adjust the `PEERPODS_LIMIT_PER_NODE` setting if needed.

1. Check the current peer pods limit of each worker node. The cluster limit is the sum of the values in the **ALLOCATABLE** column.

    ```sh
    oc get nodes -o custom-columns='NAME:.metadata.name,ALLOCATABLE:.status.allocatable.kata\.peerpods\.io/vm,CAPACITY:.status.capacity.kata\.peerpods\.io/vm'
    ```
    {: pre}

2. Check the allocated resources of a worker node. Run the command for each worker node that you want to check. In the output, look at the **Allocated resources** section.

    ```sh
    oc describe node <NODE_NAME>
    ```
    {: pre}

3. List the peer pods that exist now:

    ```sh
    oc get pods -A -o jsonpath='{range .items[?(@.spec.runtimeClassName=="kata-remote")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
    ```
    {: pre}

4. To increase the `PEERPODS_LIMIT_PER_NODE` value after installation:

    a. Update the ConfigMap.

    ```sh
    oc -n openshift-sandboxed-containers-operator patch cm peer-pods-cm \
      --type merge \
      -p '{"data":{"PEERPODS_LIMIT_PER_NODE":"24"}}'
    ```
    {: pre}

    b. Restart the Cloud API Adapter daemonset.

    ```sh
    oc -n openshift-sandboxed-containers-operator rollout restart daemonset/osc-caa-ds
    ```
    {: pre}

    c. Verify the new limit is applied. The **ALLOCATABLE** column shows the new value for each worker node.

    ```sh
    oc get nodes -o custom-columns='NAME:.metadata.name,ALLOCATABLE:.status.allocatable.kata\.peerpods\.io/vm'
    ```
    {: pre}


## Step 7: Configure a trust authority
{: #trustee}

Attestation is a critical part of confidential containers. You must validate supply chain code security, that the code running in the container wasn’t modified. You can leverage an Intel TDX chip and the `key-broker-service` protocol. The image for a `podvm` already has working TDX driver code and a `kbs_client` in it. You must configure the INITDATA with the trustee details though. 

1. Select a trustee. There are many options for trustee in confidential containers.

    - For development purposes, you might launch a [VM for a trustee](https://github.com/confidential-containers/cloud-api-adaptor/blob/main/src/cloud-api-adaptor/ibmcloud/ROKS_SETUP.md#deploy-a-test-trustee) on it.

    - To run the Red Hat build of Trustee operator on a separate cluster, see [Setting up Red Hat build of Trustee for confidential containers](/docs/openshift?topic=openshift-confidential-containers-trustee).

    - For a production-level service, you might use [Intel Trust Authority](https://docs.trustauthority.intel.com/main/articles/articles/ita/introduction.html).


2. Configure `INITDATA` for your trustee.

    a. Save the following as `initdata.toml`. Replace the three occurrences of `<TRUSTEE_ENDPOINT>` with the address of your trustee, such as `https://203.0.113.10:8080`.

    ```toml
    algorithm = "sha256"
    version = "0.1.0"

    [data]
    "aa.toml" = '''
    [token_configs]
    [token_configs.coco_as]
    url = "<TRUSTEE_ENDPOINT>"

    [token_configs.kbs]
    url = "<TRUSTEE_ENDPOINT>"
    '''

    "cdh.toml" = '''
    socket = 'unix:///run/confidential-containers/cdh.sock'
    credentials = []

    [kbc]
    name = "cc_kbc"
    url = "<TRUSTEE_ENDPOINT>"
    '''
    ```
    {: codeblock}

    b. Compress and encode the file. The command writes the result to `initdata.b64`.

    ```sh
    gzip -n -c initdata.toml | base64 | tr -d '\n' > initdata.b64
    ```
    {: pre}

    c. Add the result to the `INITDATA` setting of the `peer-pods-cm` ConfigMap.

    ```sh
    oc set data cm/peer-pods-cm -n openshift-sandboxed-containers-operator --from-file=INITDATA=initdata.b64
    ```
    {: pre}

    Do not apply the original `peer-pods-cm.yaml` file again, because it sets `INITDATA` to an empty value.
    {: note}

    d. Restart the Cloud API Adapter pods, which communicate with {{site.data.keyword.cloud_notm}}. Delete the pods, and the `osc-caa-ds` daemonset re-creates them. Then verify that the **Age** of each pod is new.

    ```sh
    oc delete pod -n openshift-sandboxed-containers-operator -l name=osc-caa-ds --wait=true
    oc get pods -n openshift-sandboxed-containers-operator -l name=osc-caa-ds
    ```
    {: pre}

    e. Optional: To test a different trustee on one pod before you change the cluster, set the contents of `initdata.b64` as an annotation on the pod. The annotation replaces the cluster `INITDATA` for that pod only.

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: mypod
      annotations:
        io.katacontainers.config.hypervisor.cc_init_data: "<CONTENTS_OF_initdata.b64>"
    spec:
      runtimeClassName: kata-remote
    ```
    {: codeblock}



## Step 8: Run a confidential container workload
{: #run-workload}

After all labels are updated to `installed`, deploy a workload by using the `kata-remote` runtime class name in a `pod.yaml` file. You can use the Hello World example as a test workload in a confidential container. 

1. Save the following as `pod.yaml`.

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      labels:
        app: helloworld
        version: v1
      name: helloworld
    spec:
      containers:
      - name: helloworld
        image: docker.io/istio/examples-helloworld-v1:1.0
        ports:
        - containerPort: 5000
      runtimeClassName: kata-remote
    ```
    {: codeblock}

1. Deploy the pod.

    ```sh
    oc apply -f pod.yaml
    ```
    {: pre}

1. Monitor the deployment in the [Virtual Servers list](https://cloud.ibm.com/infrastructure/compute/vs). When the VSI is created, it displays the **Running** state. If the VSI appears to be stuck in the **Starting** state, check the logs for issues.

    a. Get the pod names.

    ```sh
    oc get pods
    ```
    {: pre}

    b. Get the logs for one of the Cloud API Adapter pods and look for errors.

    ```sh
    oc logs osc-caa-ds-<id>
    ```
    {: pre}

1. Verify the pod by running the following command.

    ```sh
    oc describe pod/helloworld
    ```
    {: pre}

1. To check attestation, exec into the container by running the following command. 

    ```sh
    oc exec -it helloworld -- bash
    ```
    {: pre}

    Then, run the following `curl` command to get information from the trustee.

    ```sh
    curl http://127.0.0.1:8006/cdh/resource/default/kbsres1/key1
    ```
    {: pre}

    When you are finished, you can exit the container.
    ```sh
    exit
    ```
    {: pre}

1. If there are issues, review the logs in the `openshift-sandboxed-containers-operator` namespace.

    - Controller managed pod logs:

        ```sh
        oc logs pod/controller-manager-<UNIQUE_ID>
        ```
        {: pre}

    - Cloud API Adapter pod logs:

        ```sh
        oc logs pod/osc-caa-ds-<UNIQUE_ID>
        ```
        {: pre}

    - Application logs: Depends on location specified.

Your confidential containers setup is now complete! To allow only images that you signed to run, see [Enforcing signed container images in confidential containers](/docs/openshift?topic=openshift-confidential-containers-image-signing). Still need help? Check out the [troubleshooting](/docs/openshift?topic=openshift-ts-confidential-containers).



## Removing workloads and tools
{: #uninstall}

Completing these steps in the wrong order could leave resources behind that you are billed for, such as a VSI.
{: important}

### Removing workloads
{: #uninstall_workloads}

1. Delete the workloads from the cluster that use confidential containers.

    a. Show all pods that use the `kata-remote` runtime class.

    ```sh
    oc get pods -A -o jsonpath='{range .items[?(@.spec.runtimeClassName=="kata-remote")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
    ```
    {: pre}

    b. Delete the pods, which deletes the VSIs deployed for them.  

    ```sh
    oc delete -f pod.yaml
    ```
    {: pre}

    If you changed the previous ConfigMaps to invalid configurations or the credentials have been removed, the software cannot complete the API calls to remove the resources and they will have to manually be removed. Manual removal should only be used in this scenario because you might be required you to make a new OpenShift cluster or replace workers.
    {: note}

1. Delete the Kata configuration. The `kata-runtime-settings.yaml` removes the Kata from the workers, which you can watch as the labels are updated.

    a. Monitor the node labels until they are in the `waiting_for_reboot` state.

    b. [Reboot](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-reboot-cli) the workers one at a time to finish uninstalling the Kata on the worker node.

    c. If other workloads are running on this cluster, cordon the worker, drain it, and then restart it.
        
    d. Wait until the `kata-runtime-settings.yaml` deletion is finished after rebooting to continue to the next step. There are processes that must finish uninstalling after reboot.

    Do not continue if `kata-runtime-settings.yaml` resources fail to delete.
    {: important}

1. Delete the ConfigMaps.


### Uninstalling the operator
{: #uninstall_operator}

After you have removed the workloads, you can uninstall the OpenShift Sandboxed Containers Operator.

1. From OperatorHub, uninstall the operator. 

1. Confirm there are no remaining resources in the `openshift-sandboxed-containers-operator` namespace.

1. Delete the namespace.
