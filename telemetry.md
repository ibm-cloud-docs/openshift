---

copyright: 
  years: 2024, 2026
lastupdated: "2026-12-15"


keywords: telemetry, remote health, remote monitoring, cluster data, health data

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}

# Telemetry for remote health monitoring
{: #telemetry}

Telemetry is a remote health monitoring feature that collects anonymized aggregated data about your cluster, such as the health of your components and the number and types of resources in use. If you have a public cluster that runs version 4.14 or later and was provisioned on or after 28 Feb 2024, you can elect to have your own Telemetry data visible in the Red Hat Hybrid Console under your Red Hat account for your use. For more information on Telemetry, such as the type of data collected, see [Remote health monitoring with connected clusters](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/support/remote-health-monitoring-with-connected-clusters){: external} in the {{site.data.keyword.redhat_openshift_notm}} documentation. 
{: shortdesc}


## Enabling Telemetry
{: #telemetry_enable}

You can enable Telemetry during cluster creation in the {{site.data.keyword.cloud_notm}} console, or after cluster creation by updating the cluster pull secret in the CLI.

### Enabling Telemetry during cluster creation in the console
{: #telemetry-enable-ui}
{: ui}

When you create a cluster on VPC, Classic, or {{site.data.keyword.redhat_openshift_notm}} Virtualization Service (ROVS) infrastructure in the {{site.data.keyword.cloud_notm}} console, you can provide your Red Hat pull secret to enable Telemetry forwarding.

1. Log in to the [{{site.data.keyword.redhat_openshift_notm}} console](https://console.redhat.com/openshift){: external}.
2. Navigate to **Resources** > **Downloads** > **Tokens** > **Pull Secret** and download your pull secret as a JSON file or copy the pull secret content.
3. In the [{{site.data.keyword.cloud_notm}} clusters console](https://cloud.ibm.com/kubernetes/clusters), click **Create cluster** and select **Red Hat OpenShift on IBM Cloud**.
4. Configure your cluster infrastructure (VPC, Classic, or ROVS), location, and OpenShift version.
5. In the **Telemetry** section (located below the OpenShift version selection), toggle on **Enable telemetry**.
6. Upload your downloaded Red Hat pull secret JSON file, or paste the pull secret content into the field.
7. Complete your cluster configuration and click **Create**.

When you create a {{site.data.keyword.satelliteshort}} cluster, specifying your Red Hat pull secret in the Red Hat-managed licensing section also enables Telemetry insights in OpenShift Cluster Manager.
{: note}

### Enabling Telemetry for an existing cluster in the CLI
{: #telemetry-enable-cli}
{: cli}

To enable Telemetry on an existing cluster, update your pull secret by adding your OpenShift access token to allow remote health reporting. The exact steps to follow depend on your cluster version and when the cluster was created. If you are not sure if your cluster has Telemetry enabled already, see [Checking if Telemetry is enabled for a cluster](#telemetry_check).

**For version 4.13 or earlier, or version 4.14 clusters that were created before 29 Feb 2024**: If your cluster was created before 29 Feb 2024, [open a support ticket](/docs/openshift?topic=openshift-allowlist-request) and indicate that you want to enable Telemetry in your cluster. When the ticket is resolved, continue with the following steps.

**For version 4.14 clusters created on or after 29 Feb 2024**: Continue with the following steps.

1. Log in to the [{{site.data.keyword.redhat_openshift_notm}} console](https://console.redhat.com/openshift){: external}.
2. Navigate to **Resources** > **Downloads** > **Tokens** > **Pull Secret** and download the pull secret as a JSON file. Save this file as `pull-secret-rh.json`.

3. [Access your cluster in the CLI](/docs/openshift?topic=openshift-access_cluster).

4. Get your current cluster pull secret and save it to a JSON file named `pull-secret-original.json`.
    ```sh
    oc get secrets pull-secret -n openshift-config -o template='{{index .data ".dockerconfigjson"}}' | base64 -d > pull-secret-original.json
    ```
    {: pre}

5. Merge the Red Hat pull secret (`pull-secret-rh.json`) you downloaded in step 2 with the cluster pull secret (`pull-secret-original.json`) you retrieved in step 4. The merged file contains the `auths` entries from both files and is used in the next step. Run the following command to create a merged file named `pull-secret-merged.json`.
    ```sh
    jq -s '.[0] * .[1]' pull-secret-original.json pull-secret-rh.json > pull-secret-merged.json
    ```
    {: pre}

    If `jq` is not installed, install it from [jq downloads](https://jqlang.org/download/){: external} before you run this command.
    {: note}

6. Update the secret on your cluster with the merged pull secret.

    ```sh
    oc set data secret/pull-secret -n openshift-config --from-file=.dockerconfigjson=./pull-secret-merged.json
    ```
    {: pre}

7. Verify that the existing pull secret is updated. Look for the `auths` section that contains the access token.
    ```sh
    oc get secret pull-secret -n openshift-config --output="jsonpath={.data.\.dockerconfigjson}" | base64 --decode
    ```
    {: pre}

    Example `auths` section.

    ```yaml
        {
    "auths": {
        "cloud.openshift.com": {
        "auth": "<your_token>",
        "email": "<email_address>"
        }
    }
    }
    ```
    {: codeblock}

8. For classic infrastructure, [reload all worker nodes in your cluster](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-reload-cli). For VPC infrastructure, [replace all worker nodes in your cluster](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-replace-cli).

9. Open the [{{site.data.keyword.redhat_openshift_notm}} console](https://console.redhat.com/openshift){: external} and navigate to the **Clusters** page. Telemetry is enabled when your cluster type is `RHOIC`. Note that it might take a few minutes for the changes to reflect in the console. If you want to verify Telemetry enablement in the CLI, see [Checking if Telemetry is enabled for a cluster](#telemetry_check).


## Disabling Telemetry
{: #oc_disable_telemetry_reports}

You might want to disable this remote health reporting to comply with privacy laws, organizational standards, or data governance practices. To disable Telemetry, modify the global configuration for the cluster and reload or reboot all worker nodes on the cluster.

1. Check that the telemetry reporting pod runs in your cluster.
    ```sh
    oc get pods -n openshift-monitoring
    ```
    {: pre}

    Example output

    ```sh
    NAME                              READY   STATUS      RESTARTS   AGE
    telemeter-client-7cfd7cb85-lm9dt  3/3     Running     0          4d13h
    ...
    ```
    {: screen}

2. Follow the {{site.data.keyword.redhat_openshift_notm}} instructions to [update the global pull secret in the cluster to disable remote health reporting](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/support/remote-health-monitoring-with-connected-clusters){: external}.
3. To pick up the global configuration changes by reloading or rebooting the worker nodes in your cluster. [reload all the worker nodes in your cluster](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-reload-cli). For VPC infrastructure, [replace all worker nodes in your cluster](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-replace-cli).

    1. Note the **ID** of the worker nodes in your cluster.
        ```sh
        ibmcloud oc worker ls -c CLUSTER_NAME_OR_ID
        ```
        {: pre}

    2. For classic infrastructure, [reload all the worker nodes in your cluster](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-reload-cli). For VPC infrastructure, [replace all worker nodes in your cluster](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-replace-cli). Make sure to leave enough worker nodes running at the same time for you apps to avoid an outage. 


4. After the worker nodes are back in a healthy state, verify that the telemetry reporting pod no longer runs in your cluster.
    ```sh
    oc get pods -n openshift-monitoring
    ```
    {: pre}


## Checking if Telemetry is enabled for a cluster
{: #telemetry_check}

If you are not sure whether Telemetry is already enabled for a cluster, follow these steps to see if the Telemetry configuration is present in your cluster pull secret. If the configuration is present in the pull secret, Telemetry is enabled for the cluster.


1. In the CLI, set the context for your cluster and include the `--admin` option.

    ```sh
    ibmcloud oc cluster config -c CLUSTER-ID --admin
    ```
    {: pre}

2. Get the pull secret located in the `openshift-config` namespace. Note that this command extracts the data from the secret, base64 decodes it, and then outputs the information into a file. 
    ```sh
    oc get secrets pull-secret -n openshift-config -o template='{{index .data ".dockerconfigjson"}}' | base64 -d > pull-secret.json
    ```
    {: pre}

3. View the contents of the file. In the pull secret, look for the `cloud.openshift.com` authorization. If it exists, Telemetry is enabled on the cluster.

    ```sh
    cat pull-secret.json 
    ```
    {: pre}

    Example authorization in pull secret file. 

    ```yaml
    "auths": {
        "cloud.openshift.com": {
            "auth": "xyz123...",
            "email": "user@us.ibm.com"
        }
    ```
    {: screen}
