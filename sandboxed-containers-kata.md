---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: sandboxed containers, kata runtime class, bare metal, nested virtualization, pod isolation

subcollection: openshift

---


{{site.data.keyword.attribute-definition-list}}

# Running pods in VMs on bare metal workers with the kata runtime class
{: #sandboxed-containers-kata}

Run each pod in its own lightweight virtual machine (VM) on a bare metal worker node by using the `kata` runtime class of the OpenShift sandboxed containers operator. Each pod gets its own kernel instead of sharing the worker's kernel, which isolates workloads from each other and from the worker.
{: shortdesc}

This option does not use Intel TDX, so it does not provide hardware-encrypted memory or hardware-verified attestation. If you need a hardware-protected environment where secrets are released only after attestation, see [Creating confidential containers with peer pods](/docs/openshift?topic=openshift-confidential-containers). To compare the options, see [Choosing how to run sandboxed containers](/docs/openshift?topic=openshift-sandboxed-containers-overview).
{: note}

The VM runs on the worker itself, so the worker must support hardware virtualization. {{site.data.keyword.cloud_notm}} virtual servers do not support nested virtualization, so the `kata` runtime class does not run on virtual server workers. Use a bare metal worker.
{: important}

Operators earlier than 1.14 do not always restart CRI-O after the install, and do not build the guest image that the VMs need on {{site.data.keyword.openshiftlong_notm}} workers. If your operator version is earlier than 1.14, you might need to complete two workarounds in step 4. Operator 1.14 and later handle both automatically.
{: note}

## Prerequisites
{: #sandboxed-containers-kata-prereqs}

- A cluster with bare metal worker nodes. The workers must have hardware virtualization (`/dev/kvm`). To choose a bare metal flavor, see [VPC worker node flavors](/docs/openshift?topic=openshift-vpc-flavors). To add a bare metal worker pool to an existing cluster, see [Adding worker nodes to VPC clusters](/docs/openshift?topic=openshift-add-workers-vpc). If your cluster contains both bare metal and virtual server worker pools, see the mixed-cluster note in **Step 3**.
- The latest OpenShift sandboxed containers operator version that supports your cluster's OpenShift version. For the OpenShift versions that each operator release supports, refer to Red Hat's [Operator Update Information Checker](https://access.redhat.com/labs/ocpouic/?operator=sandboxed-containers-operator).
- The `oc` CLI, logged in to the cluster as a cluster administrator.
- OperatorHub enabled, with the `redhat-operators` catalog source available.
- Access from the worker node to the registry that hosts your workload image.

## Step 1: Install the operator
{: #sandboxed-containers-kata-operator}

1. Save the following as `sandboxed-containers-operator.yaml`. It creates the namespace, operator group, and subscription.

    ```yaml
    apiVersion: v1
    kind: Namespace
    metadata:
      name: openshift-sandboxed-containers-operator
    ---
    apiVersion: operators.coreos.com/v1
    kind: OperatorGroup
    metadata:
      name: openshift-sandboxed-containers-operator
      namespace: openshift-sandboxed-containers-operator
    spec:
      targetNamespaces:
      - openshift-sandboxed-containers-operator
    ---
    apiVersion: operators.coreos.com/v1alpha1
    kind: Subscription
    metadata:
      name: sandboxed-containers-operator
      namespace: openshift-sandboxed-containers-operator
    spec:
      channel: stable
      installPlanApproval: Automatic
      name: sandboxed-containers-operator
      source: redhat-operators
      sourceNamespace: openshift-marketplace
    ```
    {: codeblock}

1. Apply the file.

    ```sh
    oc apply -f sandboxed-containers-operator.yaml
    ```
    {: pre}

1. Wait about 1 minute, then verify that the operator is installed. Note the version.

    ```sh
    oc get csv -n openshift-sandboxed-containers-operator
    ```
    {: pre}

    The `sandboxed-containers-operator` cluster service version shows the phase `Succeeded`.

## Step 2: Configure the operator to run pods on the worker
{: #sandboxed-containers-kata-gates}

Create the feature gates ConfigMap. These settings install the `kata` runtime directly on the worker and turn off confidential computing.

1. Save the following as `osc-feature-gates.yaml`.

    ```yaml
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: osc-feature-gates
      namespace: openshift-sandboxed-containers-operator
    data:
      deploymentMode: "DaemonSetFallback"
      confidential: "false"
      layeredImageDeployment: "false"
    ```
    {: codeblock}

1. Apply the file.

    ```sh
    oc apply -f osc-feature-gates.yaml
    ```
    {: pre}

## Step 3: Install the runtime on the workers
{: #sandboxed-containers-kata-kataconfig}

1. Save the following as `kata-runtime-settings.yaml`. Setting `enablePeerPods` to `false` runs the VMs on the worker, not as peer pods.

    ```yaml
    apiVersion: kataconfiguration.openshift.io/v1
    kind: KataConfig
    metadata:
      name: kata-runtime-settings
      namespace: openshift-sandboxed-containers-operator
    spec:
      enablePeerPods: false
      logLevel: info
    ```
    {: codeblock}

    If your cluster has both virtual server and bare metal worker pools, you must add `kataConfigPoolSelector` to target only your bare metal worker pool. Otherwise, the operator attempts to install the runtime on virtual server workers, which cannot run virtual machines.

    ```yaml
    spec:
      enablePeerPods: false
      logLevel: info
      kataConfigPoolSelector:
        matchLabels:
          ibm-cloud.kubernetes.io/worker-pool-name: <bare_metal_pool_name>
    ```
    {: codeblock}

1. Apply the file.

    ```sh
    oc apply -f kata-runtime-settings.yaml
    ```
    {: pre}

1. Wait about 2 minutes for the install to finish. The node label changes from `waiting_to_install` to `installing` to `installed`.

    ```sh
    oc get kataconfig
    oc get nodes -L kataconfiguration.openshift.io/kata-ds-rpm-install
    ```
    {: pre}

1. Verify that the `kata` runtime class exists.

    ```sh
    oc get runtimeclass kata
    ```
    {: pre}

The node label shows `installed` when the install is complete. With an operator earlier than 1.14, the worker might still not be ready to run pods with the `kata` runtime class. Complete step 4.
{: important}

## Step 4: Verify that each worker is ready
{: #sandboxed-containers-kata-verify}

Complete this step for one worker at a time.

1. List the install pods and note the name of the pod on the worker that you are checking. The `NODE` column shows the worker. In the following commands, replace `<RPM_INSTALL_POD>` with that pod name.

    ```sh
    oc get pods -n openshift-sandboxed-containers-operator -o wide | grep osc-rpm-install
    ```
    {: pre}

1. Verify that the worker has hardware virtualization.

    ```sh
    oc exec -n openshift-sandboxed-containers-operator <RPM_INSTALL_POD> -c kata-install -- chroot /host ls -l /dev/kvm
    ```
    {: pre}

    The command lists `/dev/kvm`. If the file is missing, the worker cannot run the VMs. Do not continue. Confirm that the worker is a bare metal worker.
    {: important}

1. Verify that the install created the guest image that the VMs boot from.

    ```sh
    oc exec -n openshift-sandboxed-containers-operator <RPM_INSTALL_POD> -c kata-install -- chroot /host ls -l /var/cache/kata-containers/osbuilder-images/
    ```
    {: pre}

    The output lists `kata.kernel` and `kata.initrd`.

1. If your operator version is earlier than 1.14 and the guest image is missing, or pods fail with the events below, complete the matching workaround on this worker before you continue.

    - [Why do pods that use the `kata` runtime class fail with `failed to find runtime handler kata`?](/docs/openshift?topic=openshift-faqs#conf-cont-kata-crio) Restart CRI-O on the worker.
    - [Why do pods that use the `kata` runtime class fail with `kata.kernel does not exist`?](/docs/openshift?topic=openshift-faqs#conf-cont-kata-initrd) Build the guest image on the worker.

## Step 5: Run a test workload
{: #sandboxed-containers-kata-test}

1. Save the following as `test-kata.yaml`. The pod uses the `kata` runtime class.

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: test-kata
      namespace: default
    spec:
      runtimeClassName: kata
      containers:
      - name: helloworld
        image: docker.io/istio/examples-helloworld-v1:1.0
        ports:
        - containerPort: 5000
    ```
    {: codeblock}

1. Deploy the pod.

    ```sh
    oc apply -f test-kata.yaml
    ```
    {: pre}

1. Wait for the pod to show `Running`, then test it.

    ```sh
    oc get pod test-kata
    oc exec test-kata -- curl -s http://127.0.0.1:5000/hello
    ```
    {: pre}

    Example output of the `curl` command:

    ```sh
    Hello version: v1, instance: test-kata
    ```
    {: screen}

1. Verify that the pod runs in its own VM. A `qemu-kvm` process named `sandbox-<id>` exists on the worker.

    ```sh
    oc exec -n openshift-sandboxed-containers-operator <RPM_INSTALL_POD> -c kata-install -- chroot /host pgrep -a qemu
    ```
    {: pre}

    The kernel version that `uname -r` prints inside the pod matches the worker's. Use the `qemu-kvm` process, not `uname`, to verify isolation.
    {: note}

If a step fails, see [Troubleshooting pods that use the kata runtime class](/docs/openshift?topic=openshift-ts-sandboxed-containers-kata).

## Limitations
{: #sandboxed-containers-kata-gaps}

On operator versions earlier than 1.14, the guest image is tied to the worker's kernel version. Repeat the guest image workaround in step 4 after you update a worker to a new kernel version, reboot it onto a new kernel, or replace it.
{: note}
