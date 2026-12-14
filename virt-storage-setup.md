---

copyright:
  years: 2025, 2026
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: openshift, virtualization, storage, odf, vpc file, openshift data foundation

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}

# Setting up storage for OpenShift Virtualization
{: #virt-storage-setup}

[Virtual Private Cloud]{: tag-vpc}
[4.17 and later]{: tag-red}
[Bare metal worker nodes only]{: tag-warm-gray}
[RHCOS only]{: tag-magenta}

OpenShift Virtualization requires storage that supports ReadWriteMany (RWX) access mode for VM disks, live migration, and snapshots. You can use OpenShift Data Foundation (ODF) or {{site.data.keyword.filestorage_vpc_short}} as your storage solution.
{: shortdesc}


[OpenShift Virtualization Service](/docs/openshift?topic=openshift-rovs-getting-started) includes pre-configured storage - no manual setup required.
{: tip}


## Before you begin
{: #virt-storage-prereqs}

- Create a {{site.data.keyword.openshiftlong_notm}} cluster with bare metal worker nodes. For more information, see [Creating VPC clusters](/docs/openshift?topic=openshift-cluster-create-vpc-gen2).
- Ensure your cluster meets the [prerequisites for OpenShift Virtualization](/docs/openshift?topic=openshift-virt-plan#virt-prereqs).
- Decide which storage solution to use based on your workload requirements. For guidance, see [Planning your storage solution](/docs/openshift?topic=openshift-virt-plan#virt-plan-storage).

Your cluster must have exactly one properly configured storage solution before installing OpenShift Virtualization.
{: important}

## Setting up OpenShift Data Foundation
{: #virt-storage-odf}

OpenShift Data Foundation (ODF) is recommended for production workloads that require high performance, snapshots, and cloning capabilities.


This section applies only to manual OpenShift Virtualization deployments. If you're using [OpenShift Virtualization Service](/docs/openshift?topic=openshift-rovs-getting-started), ODF is pre-configured and you don't need to follow these steps.
{: note}


### Prerequisites for ODF
{: #virt-storage-odf-prereqs}

Bare metal worker nodes with local NVME storage
:   Use flavors with the `d` suffix that include local NVME disks.

Worker node requirements
:   ODF requires at least 3 worker nodes for high availability and data redundancy.

Zone configuration
:   - **OpenShift Virtualization deployments**: Single-zone clusters are recommended to minimize storage latency for VM workloads. While multi-zone deployments provide better high availability, cross-zone storage replication can impact VM performance.
    - **General ODF deployments**: At least 3 zones are recommended for high availability and disaster recovery.

### Installing ODF from the console
{: #virt-storage-odf-ui}

1. Log in to your {{site.data.keyword.cloud_notm}} account and navigate to your cluster.

2. Click **Add-ons** in the cluster navigation.

3. On the **OpenShift Data Foundation** card, click **Install**.

4. Select the **Local Storage** option.
   
   Remote block volume attachment is not supported for VPC bare metal nodes.
   {: note}

5. Choose one of the following discovery methods:

   **Automatic discovery (recommended)**
   :   Select **Automatic discovery** to automatically detect and use available disks on your bare metal worker nodes.

   **Manual disk specification**
   :   If you prefer to specify disks manually, follow these steps:

   1. Log in to each worker node to identify available disks.
      ```sh
      oc debug node/<node-name>
      ```
      {: pre}

   2. Allow host binaries.
      ```sh
      chroot /host
      ```
      {: pre}

   3. List available devices.
      ```sh
      lsblk
      ```
      {: pre}

   4. Find the by-id for each disk.
      ```sh
      ls -l /dev/disk/by-id/
      ```
      {: pre}

   5. Add the disk IDs in the **OSD pod disk IDs** parameter.

6. Configure additional parameters as needed:
   - **Resource profile**: Choose `balanced` or `performance` based on your workload
   - **Encryption**: Enable encryption with {{site.data.keyword.hscrypto}} if required
   - **Number of OSD disks**: Specify the number of disks per worker node

7. Click **Install** to deploy ODF.

For more information about ODF parameters, see [OpenShift Data Foundation parameter reference](/docs/openshift?topic=openshift-openshift_storage_parameters).

### Installing ODF from the CLI
{: #virt-storage-odf-cli}

1. Review the available add-on options.
   ```sh
   ibmcloud oc cluster addon options --addon openshift-data-foundation --version 4.22.0
   ```
   {: pre}

2. Enable the OpenShift Data Foundation add-on with automatic disk discovery and virtualization support.
   ```sh
   ibmcloud oc cluster addon enable openshift-data-foundation \
     -c CLUSTER-NAME \
     --version 4.22.0 \
     --param "odfDeploy=true" \
     --param "osdStorageClassName=localblock" \
     --param "autoDiscoverDevices=true" \
     --param "resourceProfile=performance" \
     --param "autoDetectFlexibleScaling=true" \
     --param "setDefaultStorageClassForVirtualization=true"
   ```
   {: pre}

3. Verify the add-on is in a Ready state.
   ```sh
   oc get storagecluster -n openshift-storage
   ```
   {: pre}

   Example output:
   ```sh
   NAME                 AGE   PHASE   EXTERNAL   CREATED AT             VERSION
   ocs-storagecluster   53m   Ready              2025-03-10T12:20:52Z   4.20.0
   ```
   {: screen}

### Verifying ODF installation
{: #virt-storage-odf-verify}

1. Check the storage cluster status.
   ```sh
   oc get storagecluster -n openshift-storage
   ```
   {: pre}

2. Verify that storage classes are available.
   ```sh
   oc get storageclass | grep ocs
   ```
   {: pre}

3. Confirm that ODF pods are running.
   ```sh
   oc get pods -n openshift-storage
   ```
   {: pre}

For more information about deploying ODF, see [Deploying OpenShift Data Foundation on VPC clusters](/docs/openshift?topic=openshift-deploy-odf-vpc).


## Option 2: Setting up VPC File Storage
{: #virt-storage-vpc-file}

{{site.data.keyword.filestorage_vpc_short}} delivers persistent, network-attached NFS storage for virtual machines on OpenShift Virtualization. It allows VMs to share storage across worker nodes with `ReadWriteMany` (RWX) access mode and live migration support.

This section applies to manual OpenShift Virtualization deployments. If you use [OpenShift Virtualization Service](/docs/openshift?topic=openshift-rovs-getting-started), storage is pre-configured with ODF.
{: note}

For the complete end-to-end setup guide, including boot volume management, cloning workflows, and advanced configurations, see the [File Storage for VPC with OpenShift Virtualization solution guide](/docs/virtualization-solutions?topic=virtualization-solutions-file-storage-vpc-virtualization).

### Why and when to use File Storage for VPC
{: #virt-storage-vpc-file-why-when}

Why use {{site.data.keyword.filestorage_vpc_short}}:

Managed service
:   {{site.data.keyword.cloud_notm}} provisions and manages the underlying file shares. You do not need to manage storage daemons or dedicate local NVMe drives on worker nodes.

Flexible performance and cost
:   Storage classes correspond to IOPS tiers, allowing you to assign appropriate performance levels to each VM disk and pay only for provisioned capacity and IOPS.

Data protection
:   Supports Kubernetes `VolumeSnapshots` and zone-to-zone file share replication.

When to choose {{site.data.keyword.filestorage_vpc_short}}:

- You want fully managed shared storage without running a Ceph storage cluster.
- You deploy on bare metal worker nodes that do not have secondary local NVMe drives (flavors without the `d` or `de` suffix).
- Your workloads have moderate I/O requirements, or you want cost-optimized tiers for non-production environments.

Review the following limitations before you deploy:

- Encryption in transit is not supported for NFS storage.
- Raw CSI-level PVC cloning (`csi-clone`) is not supported. OpenShift Virtualization clones VM disks by using snapshot-based cloning or host-assisted copy cloning instead.
- Thin provisioning and Red Hat Advanced Cluster Management (ACM) disaster recovery are not supported.

### Prerequisites for VPC File Storage
{: #virt-storage-vpc-file-prereqs}

- Any supported bare metal worker node flavor running Red Hat CoreOS (RHCOS).
- Outbound traffic protection disabled on the cluster to pull required images.
- Cluster administrator access.

### Step 1: Disable VPC Block Storage as default
{: #virt-storage-vpc-file-disable-block}

1. Edit the VPC Block CSI driver configmap.
   ```sh
   oc edit cm addon-vpc-block-csi-driver-configmap -n kube-system
   ```
   {: pre}

2. Set `IsStorageClassDefault` to `false`.
   ```yaml
   data:
     IsStorageClassDefault: "false"
   ```
   {: codeblock}

3. Save and exit the editor.

### Step 2: Install the VPC File CSI driver
{: #virt-storage-vpc-file-install}

#### From the console
{: #virt-storage-vpc-file-install-console}

1. In your cluster dashboard, click **Add-ons**.

2. Locate the **File Storage for VPC** add-on.

3. Click **Install**.

4. Wait for the add-on to reach a **Normal** state.

#### From the CLI
{: #virt-storage-vpc-file-install-cli}

1. Enable the VPC File CSI driver add-on.
   ```sh
   ibmcloud ks cluster addon enable vpc-file-csi-driver -c <cluster-name>
   ```
   {: pre}

2. Verify the add-on is enabled.
   ```sh
   ibmcloud ks cluster addon ls -c <cluster-name>
   ```
   {: pre}

### Step 3: Set a default storage class
{: #virt-storage-vpc-file-default}

1. List available storage classes.
   ```sh
   oc get storageclass | grep vpc-file
   ```
   {: pre}

2. Select an appropriate storage class based on your workload:
   - `ibmc-vpc-file-ocpvirt-1000-iops` or `ibmc-vpc-file-ocpvirt-3000-iops`: Pre-defined storage classes for OpenShift Virtualization.
   - `ibmc-vpc-file-1000-iops` or `ibmc-vpc-file-3000-iops`: For general virtual machine disks (`Delete` reclaim policy).
   - `ibmc-vpc-file-retain-500-iops`: For boot volume golden images or production VM disks where you want to prevent automatic deletion (`Retain` reclaim policy).
   - `ibmc-vpc-file-metro-1000-iops`: Uses `WaitForFirstConsumer` binding for multi-zone deployments.

   For a complete list of storage classes, see [Storage classes for OpenShift Virtualization](/docs/openshift?topic=openshift-storage-file-vpc-sc-ref#storage-file-vpc-sc-ocpvirt).

3. Set your chosen storage class as the cluster default by editing the configmap:
   ```sh
   oc edit cm addon-vpc-file-csi-driver-configmap -n kube-system
   ```
   {: pre}

4. Set the `SET_DEFAULT_STORAGE_CLASS` field to your chosen storage class (for example, `ibmc-vpc-file-1000-iops`).
   ```yaml
   data:
     SET_DEFAULT_STORAGE_CLASS: "ibmc-vpc-file-1000-iops"
   ```
   {: codeblock}

5. Save and exit the editor, and verify the default storage class:
   ```sh
   oc get storageclass | grep "(default)"
   ```
   {: pre}

### Step 4: Configure storage profiles for VPC File Storage
{: #virt-storage-vpc-file-profiles}

In OpenShift Virtualization 4.21.17 or later and 4.22.7 or later, the Containerized Data Importer (CDI) automatically configures `StorageProfiles` for `vpc.file.csi.ibm.io` with `ReadWriteMany` access mode and `Filesystem` volume mode.

If you use an earlier version of OpenShift Virtualization, manually patch the storage profiles after installing the OpenShift Virtualization Operator:

```sh
for sp in $(oc get storageprofile.cdi.kubevirt.io -o json | jq -r '.items[] | select(.status.provisioner == "vpc.file.csi.ibm.io") | .metadata.name'); do
  oc patch storageprofile.cdi.kubevirt.io "$sp" --type=merge -p '{
    "spec": {
      "claimPropertySets": [
        {
          "accessModes": ["ReadWriteMany"],
          "volumeMode": "Filesystem"
        }
      ]
    }
  }'
done
```
{: pre}

### Step 5: Configure the default VolumeSnapshotClass
{: #virt-storage-vpc-file-snapshotclass}

Before you provision virtual machines or use snapshot-based cloning with {{site.data.keyword.filestorage_vpc_short}}, configure the default `VolumeSnapshotClass`:

```sh
oc patch volumesnapshotclass ibmc-vpc-file-csi-snapclass -p '{"metadata": {"annotations": {"snapshot.storage.kubernetes.io/is-default-class": "true"}}}'
```
{: pre}

### Step 6: Verifying VPC File Storage installation
{: #virt-storage-vpc-file-verify}

1. Verify that the VPC File CSI driver pods are running.
   ```sh
   oc get pods -n kube-system | grep vpc-file
   ```
   {: pre}

2. Test storage provisioning by creating a test PVC.
   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: test-pvc
   spec:
     accessModes:
     - ReadWriteMany
     resources:
       requests:
         storage: 20Gi
   ```
   {: codeblock}

3. Verify the PVC is bound, then delete it.
   ```sh
   oc get pvc test-pvc
   oc delete pvc test-pvc
   ```
   {: pre}

### Planning considerations and best practices
{: #virt-storage-vpc-file-best-practices}

Review the following operational best practices when planning virtual machine storage on {{site.data.keyword.filestorage_vpc_short}}:

- **Cloning strategies**: OpenShift Virtualization supports snapshot-based cloning (fastest, keeps data in storage backend) and host-assisted copy cloning (copies data over the cluster network, useful for cross-storage-class copies). For configuration details and scenarios, see [Clone strategy for File Storage for VPC](/docs/virtualization-solutions?topic=virtualization-solutions-file-storage-vpc-virtualization#clone-strategy-vpc-file).
- **IOPS and capacity sizing**: Sizing must satisfy the minimum capacity required for the selected IOPS tier (for example, 3000 IOPS requires at least 80 GiB). PVC requests with invalid combinations fail with `shares_profile_capacity_iops_invalid`. For the sizing matrix, see [IOPS and capacity relationship for zonal file shares](/docs/virtualization-solutions?topic=virtualization-solutions-file-storage-vpc-virtualization#iops-capacity).
- **Volume cleanup with Retain reclaim policy**: Storage classes with a `Retain` reclaim policy preserve file shares after PVC deletion. When using `Retain` classes, administrators must clean up released `PersistentVolumes` and their backend file shares manually. For guidance, see [Storage class selection](/docs/virtualization-solutions?topic=virtualization-solutions-file-storage-vpc-virtualization#storageclass-selection).

## Storage comparison
{: #virt-storage-comparison}

| Feature | OpenShift Data Foundation | VPC File Storage |
|---------|---------------------------|------------------|
| Performance | High (local NVMe disks) | Moderate to high (network storage with selectable IOPS) |
| Snapshots | Supported (`VolumeSnapshots`) | Supported (`VolumeSnapshots` via CSI driver) |
| Cloning | Supported (CSI clone and snapshot) | Supported (Snapshot-based and host-assisted copy) |
| Live migration | Supported (`ReadWriteMany`) | Supported (`ReadWriteMany`) |
| Multi-zone HA | Supported (3+ zones) | Supported (`WaitForFirstConsumer` binding) |
| Storage management | Self-managed Ceph cluster | Fully managed by {{site.data.keyword.cloud_notm}} |
| Cost model | Included with node hardware / ODF licensing | Pay-as-you-go capacity and IOPS |
| Best for | Intensive I/O and production database VMs | Managed shared storage, cost-optimized tiers, and general VM workloads |
{: caption="Storage solution comparison" caption-side="bottom"}

## Troubleshooting storage setup
{: #virt-storage-troubleshoot}

### ODF installation fails
{: #virt-storage-ts-odf-fail}

If ODF installation fails, check the following:

- Verify that your bare metal nodes have local NVME storage
- Ensure you have at least 3 worker nodes
- Check that disks are unmounted and unformatted
- Review ODF operator logs: `oc logs -n openshift-storage -l app=ocs-operator`

### VPC File Storage PVCs remain pending
{: #virt-storage-ts-vpc-pending}

If PVCs remain in a pending state:

- Verify that the VPC File CSI driver add-on is installed and healthy.
- Check that the requested capacity satisfies the minimum size for the IOPS tier. Sizing mismatches fail with `shares_profile_capacity_iops_invalid`.
- Ensure storage profiles are configured with `ReadWriteMany` access mode and `Filesystem` volume mode.
- Review CSI driver logs: `oc logs -n kube-system -l app=ibm-vpc-file-csi-controller`.

### Storage profiles not updated
{: #virt-storage-ts-profiles}

If storage profiles do not show the correct configuration:

- Ensure the OpenShift Virtualization Operator is installed.
- In OpenShift 4.21.17+ or 4.22.7+, storage profiles for `vpc.file.csi.ibm.io` are updated automatically.
- On earlier versions, manually patch storage profiles by using the script in [Step 4](#virt-storage-vpc-file-profiles).

## Next steps
{: #virt-storage-next-steps}

After setting up storage:

1. [Install the OpenShift Virtualization Operator](/docs/openshift?topic=openshift-oc-virtualization)
2. [File Storage for VPC with OpenShift Virtualization solution guide](/docs/virtualization-solutions?topic=virtualization-solutions-file-storage-vpc-virtualization)
3. [Creating virtual machines with VPC File Storage](/docs/openshift?topic=openshift-virt-vpc-file-vm-create)
4. [Tuning ODF performance for virtualization](/docs/openshift?topic=openshift-odf-virt-performance)
