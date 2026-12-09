---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-09"


keywords: openshift

subcollection: openshift
content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}




# How do I troubleshoot confidential containers?
{: #ts-confidential-containers}
{: support}


Review these possible issues with confidential containers that use peer pods and the `kata-remote` runtime class. If your pods use the `kata` runtime class on a bare metal worker, see [Why do pods that use the `kata` runtime class fail to start?](/docs/openshift?topic=openshift-ts-sandboxed-containers-kata).
{: tsSymptoms}


The issues could be caused by a misconfiguration during setup.
{: tsCauses}


To start troubleshooting issues, run the following commands to gather as much data about your confidential containers as you can.
{: tsResolve}

1. Gather information about the operator.
    ```bash
    oc get csv -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc describe csv -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc get all -n openshift-sandboxed-containers-operator
    ```
    {: pre}

1. Retrieve logs and events from all pods related to the DaemonSets.

    ```bash
    oc describe pod/osc-caa-ds-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc logs pod/osc-caa-ds-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc describe pod/osc-config-sync-install-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc logs pod/osc-config-sync-install-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc describe pod/osc-rpm-install-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc logs pod/osc-rpm-install-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

1. Gather information about the pods.

    a. Gather information about the controller manager.

    ```bash
    oc describe pod/controller-manager-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc logs pod/controller-manager-<random string> -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    b. Gather logs for a random string.

    ```bash
    oc logs pod/<random string>
    ```
    {: pre}

    ```bash
    oc describe pod/<random string>
    ```
    {: pre}

    c. Gather information about the `openshift-sandboxed-containers-operator-bundle`.

    ```bash
    oc logs pod/trikprot-openshift-sandboxed-containers-operator-bundle-<version>
    ```
    {: pre}

    ```bash
    oc describe pod/trikprot-openshift-sandboxed-containers-operator-bundle-<version>
    ```
    {: pre}

1. Gather information about the ConfigMaps.

    a. Gather information about the feature gates.
    ```bash
    oc get configmap/osc-feature-gates -n openshift-sandboxed-containers-operator -o yaml
    ```
    {: pre}

    b. Gather information about the peer pods.
    ```bash
    oc get configmap/peer-pods-cm -n openshift-sandboxed-containers-operator -o yaml
    ```
    {: pre}

    c. Gather information about the secrets.

    ```bash
    oc get secret/auth-json-secret -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    ```bash
    oc get secret/peer-pods-secret -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    d. Gather information about the KataConfig.

    ```bash
    oc get kataconfigs.kataconfiguration.openshift.io/kata-runtime-settings -n openshift-sandboxed-containers-operator -o yaml
    ```
    {: pre}

    e. Gather information about the Custom Resource Definitions.

    ```bash
    oc get crd/peerpods.confidentialcontainers.org
    ```
    {: pre}

    ```bash
    oc get crd/kataconfigs.kataconfiguration.openshift.io
    ```
    {: pre}

1. Check peer pods capacity and limits.

    a. Check the current peer pods limit of each worker node. The cluster limit is the sum of the values in the **ALLOCATABLE** column.

    ```bash
    oc get nodes -o custom-columns='NAME:.metadata.name,ALLOCATABLE:.status.allocatable.kata\.peerpods\.io/vm,CAPACITY:.status.capacity.kata\.peerpods\.io/vm'
    ```
    {: pre}

    b. Check the allocated resources of a worker node. Run the command for each worker node that you want to check. In the output, look at the **Allocated resources** section.

    ```bash
    oc describe node <NODE_NAME>
    ```
    {: pre}

    c. List the peer pods that exist now.

    ```bash
    oc get pods -A -o jsonpath='{range .items[?(@.spec.runtimeClassName=="kata-remote")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
    ```
    {: pre}

## Common issues and resolutions
{: #ts-confidential-containers-common}

### Insufficient kata.peerpods.io/vm error
{: #ts-conf-cont-insufficient-vm}

If you see an error like the following when scheduling peer pods:

```sh
Warning FailedScheduling 0/30 nodes are available: 9 Insufficient kata.peerpods.io/vm. preemption: 0/30 nodes are available: 9 No preemption victims found for incoming pod.
```

This error indicates that you have reached the `PEERPODS_LIMIT_PER_NODE` limit on your worker nodes. The default limit is 10 peer pods per worker node.

To resolve this issue:

1. Verify the current limit and how many peer pods are running.

    ```bash
    oc get nodes -o custom-columns='NAME:.metadata.name,ALLOCATABLE:.status.allocatable.kata\.peerpods\.io/vm,CAPACITY:.status.capacity.kata\.peerpods\.io/vm'
    ```
    {: pre}

2. Increase the `PEERPODS_LIMIT_PER_NODE` value in the `peer-pods-cm` ConfigMap. For more information, see [Creating confidential containers](/docs/openshift?topic=openshift-confidential-containers).

    ```bash
    oc -n openshift-sandboxed-containers-operator patch cm peer-pods-cm \
      --type merge \
      -p '{"data":{"PEERPODS_LIMIT_PER_NODE":"24"}}'
    ```
    {: pre}

3. Restart the Cloud API Adapter daemonset.

    ```bash
    oc -n openshift-sandboxed-containers-operator rollout restart daemonset/osc-caa-ds
    ```
    {: pre}

4. Verify the new limit is applied. The **ALLOCATABLE** column shows the new value for each worker node.

    ```bash
    oc get nodes -o custom-columns='NAME:.metadata.name,ALLOCATABLE:.status.allocatable.kata\.peerpods\.io/vm'
    ```
    {: pre}

For more information about peer pods limits and capacity planning, see [How many peer pods can I run per worker node?](/docs/openshift?topic=openshift-faqs#conf-cont-peerpods-limit).

### IAM authentication error after upgrading to OSC Operator 1.12.1
{: #ts-conf-cont-iam-auth-error}

If you see an error similar to the following in the Cloud API Adapter (CAA) logs after upgrading to OpenShift Sandboxed Containers Operator version 1.12.1:
{: tsSymptoms}

```sh
cloud-api-adaptor: cluster error with:
 Unauthorized
further details:
 {
    "StatusCode": 401,
    "Result": {
        "code": "A0007",
        "description": "You do not have the correct permissions to perform this action..."
    }
}
```
{: screen}

Version 1.12.1 introduced a new requirement to automatically fetch the cluster's security group from the IBM Cloud IKS cluster service API. When you use `IBMCLOUD_IAM_PROFILE_ID` for authentication (compute resource identity), the IAM profile might not have the necessary permissions to query the cluster service API.
{: tsCauses}

Choose one of the following options.
{: tsResolve}

Grant additional IAM permissions (recommended)
:   Update the IAM profile to include permissions for the IKS cluster service API, specifically the ability to call `GetClusterTypeSecurityGroups()`. Contact your IBM Cloud administrator to add the required permissions.

Explicitly set the security group ID
:   Configure the `IBMCLOUD_VPC_SG_ID` environment variable in the `peer-pods-cm` ConfigMap to bypass the automatic cluster security group lookup. Then restart the Cloud API Adapter daemonset.

    1. Patch the ConfigMap with your security group ID.

        ```sh
        oc -n openshift-sandboxed-containers-operator patch cm peer-pods-cm \
          --type merge \
          -p '{"data":{"IBMCLOUD_VPC_SG_ID":"<your-security-group-id>"}}'
        ```
        {: pre}

    2. Restart the Cloud API Adapter daemonset.

        ```sh
        oc -n openshift-sandboxed-containers-operator rollout restart daemonset/osc-caa-ds
        ```
        {: pre}

Switch to API key authentication
:   Switch from `IBMCLOUD_IAM_PROFILE_ID` to `IBMCLOUD_API_KEY` authentication. API key authentication uses a service ID with explicit IAM policies, which you can scope to include the required cluster service permissions. Update the `peer-pods-secret` secret with your API key instead of the IAM profile ID.

For more information about the underlying change, see the [upstream cloud-api-adaptor commit dde66055](https://github.com/openshift/cloud-api-adaptor/commit/dde66055d071decc7419e9d493c7e2b238542fca){: external}.

### Insufficient CPU error
{: #ts-conf-cont-insufficient-cpu}

If you see an error like the following when scheduling peer pods:

```sh
Warning FailedScheduling 0/3 nodes are available: 3 Insufficient cpu. preemption: 0/3 nodes are available: 3 No preemption victims found for incoming pod.
```

This error indicates that your worker nodes do not have enough CPU resources available. Each peer pod consumes approximately 250m CPU on the worker node for the Kubernetes pod construct, even though the actual workload runs in a separate VSI.

To resolve this issue:

1. Check the CPU allocation on your worker nodes. Run the command for each worker node that you want to check. In the output, look at the **Allocated resources** section.

    ```bash
    oc describe node <NODE_NAME>
    ```
    {: pre}

2. Choose one of the following options:

    - Add more worker nodes to your cluster
    - Use worker nodes with more vCPUs
    - Reduce the `PEERPODS_LIMIT_PER_NODE` value to match your worker node capacity
    - Remove other workloads from the worker nodes to free up CPU resources
