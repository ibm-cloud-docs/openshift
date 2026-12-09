---

copyright: 
  years: 2014, 2026
lastupdated: "2026-12-09"


keywords: planning, storage, cluster, container storage, cloud storage, kubernetes service, openshift

subcollection: openshift


---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.openshiftlong_notm}} storage overview
{: #storage-plan}

[Virtual Private Cloud]{: tag-vpc} [Classic infrastructure]{: tag-classic-inf} [{{site.data.keyword.satelliteshort}}]{: tag-satellite}

Review the following sections for an overview of the available storage options for your cluster.
{: shortdesc}

Before you can decide what type of storage is the correct solution for your {{site.data.keyword.openshiftlong}} clusters, you must understand the {{site.data.keyword.cloud_notm}} infrastructure provider, your app requirements, the type of data that you want to store, and how often you want to access this data.

Decide whether your data must be permanently stored.
:   **Persistent storage:** Data stored on persistent storage persists even when the container, the worker node, or the cluster is removed. Use persistent storage in stateful apps, core business data or data that must be available due to legal requirements, such as a defined retention period. Persistent storage is also a good option for auditing.

:   **Non-persistent storage:** Your data can be removed when the container, the worker node, or the cluster is removed. Non-persistent storage is typically used for logging information, such as system logs or container logs, development testing, or when you want to access data from the host's file system.

If you must persist your data, analyze if your app requires a specific type of storage. When you use an existing app, the app might be designed to store data in one of the following ways.
:   **In a file system:** The data can be stored as a file in a directory. For example, you could store this file on your local hard disk. Some apps require data to be stored in a specific file system, such as `nfs` or `ext4` to optimize the data store and achieve performance goals.
:   **In a database:** The data must be stored in a database that follows a specific schema. Some apps come with a database interface that you can use to store your data. For example, WordPress is optimized to store data in a MySQL database. In these cases, the type of storage is selected for you.

Determine the type of data that you want to store.
:   **Structured data:** Data that you can store in a relational database where you have a table with columns and rows. Data in tables can be connected by using keys and is usually easy to access due to the pre-defined data model. Examples are phone numbers, account numbers, Social Security numbers, or postal codes.
:   **Semi-structured data:** Data that does not fit into a relational database, but that comes with some organizational properties that you can use to read and analyze this data more easily. Examples are markup language files such as CSV, XML, or JSON.  
:   **Unstructured data:** Data that does not follow an organizational pattern and that is so complex that you can't store it in a relational database with pre-defined data models. To access this data, you need advanced tools and software. Examples are email messages, videos, photos, audio files, presentations, social media data, or web pages.

If you have structured and unstructured data, try to store each data type separately in a storage solution that is designed for this data type. Using an appropriate storage solution for your data type eases up access to your data and gives you the benefits of performance, scalability, durability, and consistency.
{: tip}

Analyze how you want to access your data. Storage solutions are usually designed and optimized to support read or write operations.  
:   **Read-only:** You don't want to write or change your data. Your data is read-only.
:   **Read and write:** You want to read, write, and change your data. For data that is read and written, it is important to understand if the operations are read-heavy, write-heavy, or balanced.

Determine the frequency that your data is accessed.
:   **Hot data:** Data that is accessed frequently. Common use cases are web or mobile apps.
:   **Cool or warm data:** Data that is accessed infrequently, such as once a month or less. Common use cases are archives, short-term data retention, or disaster recovery.
:   **Cold data:** Data that is rarely accessed, if at all. Common use cases are archives, long-term backups, historical data.
:   **Frozen data:** Data that is not accessed and that you need to keep due to legal reasons.

If you can't predict the frequency or the frequency does not follow a strict pattern, determine whether your workloads are read-heavy, write-heavy, or balanced. Then, look at the storage option that fits your workload and investigate what storage tier gives you the flexibility that you need. For example, {{site.data.keyword.cos_full_notm}} provides a `flex` storage class that considers how frequent data is accessed in a month and takes into account this measurement to optimize your monthly billing.
{: tip}

Investigate if your data must be shared across multiple app instances, zones, or regions.
:   **Access across pods:** When you use Kubernetes persistent volumes to access your storage, you can determine the number of pods that can mount the volume at the same time. Some storage solutions can be accessed by one pod at a time only. With other storage solutions, you can share volume across multiple pods.
:   **Access across zones and regions:** You might require your data to be accessible across zones or regions. Some storage solutions, such as file and block storage, are data center-specific and can't be shared across zones in a multizone cluster setup.

If you want to make your data accessible across zones or regions, make sure to consult your legal department to verify that your data can be stored in multiple zones or a different country.
{: note}

Understand other storage characteristics that impact your choice.
:   **Consistency:** The guarantee that a read operation returns the latest version of a file. Storage solutions can provide `strong consistency` when you are guaranteed to always receive the latest version of a file, or `eventual consistency` when the read operation might not return the latest version. You often find eventual consistency in geographically distributed systems where a write operation first must be replicated across all instances.
:   **Performance:** The time that it takes to complete a read or write operation.
:   **Durability:** The guarantee that a write operation that is committed to your storage survives permanently and does not get corrupted or lost, even if gigabytes or terabytes of data are written to your storage at the same time.
:   **Resiliency:** The ability to recover from an outage and continue operations, even if a hardware or software component failed. For example, your physical storage experiences a power outage, a network outage, or is destroyed during a natural disaster.
:   **Availability:** The ability to provide access to your data, even if a data center or a region is unavailable. Availability for your data is usually achieved by adding redundancy and setting up failover mechanisms.
:   **Scalability:** The ability to extend capacity and customize performance based on your needs.
:   **Encryption:** The masking of data to prevent visibility when data is accessed by an unauthorized user.

Secondary local storage must be added at the time of worker pool creation. Manually adding storage from the infrastructure level after creating a worker pool is not supported and does not result in additional ephemeral storage in the cluster.
{: note}

## Storage options at a glance
{: #storage-plan-comparison}

Use the following table to quickly compare all available storage options and find the right fit for your workload. For detailed characteristics of each storage type, see the sections that follow.

| Storage type | Infrastructure | Multizone capable | Access modes | Encryption | Best for | Get started |
| --- | --- | --- | --- | --- | --- | --- |
| {{site.data.keyword.filestorage_short}} | Classic | No | RWX, ROX, RWO | At rest | Shared file access in a single zone | [Set up {{site.data.keyword.filestorage_short}}](/docs/openshift?topic=openshift-file_storage) |
| {{site.data.keyword.blockstorageshort}} | Classic | No | RWO | At rest | High-performance single-pod workloads in a single zone | [Set up {{site.data.keyword.blockstorageshort}}](/docs/openshift?topic=openshift-block_storage) |
| {{site.data.keyword.filestorage_vpc_short}} | VPC | No (dp2 profile); Yes (RFS profile, Beta) | RWX, RWO | At rest (default); customer-managed at rest and in transit available | Shared file access, stateful workloads requiring RWX | [Set up {{site.data.keyword.filestorage_vpc_short}}](/docs/openshift?topic=openshift-storage-file-vpc-install) |
| {{site.data.keyword.block_storage_is_short}} | VPC | No | RWO | At rest (default); customer-managed at rest available | Databases, high-performance single-pod workloads | [Set up {{site.data.keyword.block_storage_is_short}}](/docs/openshift?topic=openshift-vpc-block) |
| {{site.data.keyword.cos_full_notm}} | Classic, VPC, Satellite | Yes | RWX, ROX | In transit and at rest | Geographically distributed data, backups, static content | [Set up {{site.data.keyword.cos_full_notm}}](/docs/openshift?topic=openshift-storage-cos-understand) |
| Portworx | Classic, VPC, Satellite | Yes | RWX, RWO | At rest and in transit (BYOK supported) | Stateful apps, databases, multizone clusters | [Set up Portworx](/docs/openshift?topic=openshift-storage_portworx_about) |
| OpenShift Data Foundation | Classic, VPC, Satellite | Yes | RWX, ROX, RWO | At rest and in transit (BYOK with {{site.data.keyword.keymanagementserviceshort}} or HPCS) | Write-intensive workloads, OpenShift stateful apps | [Deploy OpenShift Data Foundation](/docs/openshift?topic=openshift-ocs-storage-prep#odf-deploy-options) |
| {{site.data.keyword.cloud_notm}} Databases | Classic, VPC, Satellite | Yes | N/A | At rest and in-flight | Managed relational and non-relational databases | [Connect a Cloud Databases deployment](/docs/cloud-databases?topic=cloud-databases-tutorial-k8s-app) |
{: row-headers}
{: class="comparison-table"}
{: caption="Storage options for {{site.data.keyword.openshiftlong_notm}} clusters" caption-side="bottom"}
{: summary="This table has row and column headers. The row headers identify the storage type. The column headers describe key characteristics. To understand the characteristics of a storage type, navigate to the row for that storage type and read across the columns."}
{: #storage-plan-comparison-table}

## How to choose your storage type
{: #storage-plan-how-to-choose}

Use the following guidance to narrow down your options based on your workload requirements.

- **If you need shared file access across multiple pods or worker nodes,** use {{site.data.keyword.filestorage_vpc_short}} (VPC) or {{site.data.keyword.filestorage_short}} (Classic). Both support ReadWriteMany (RWX) access mode. For VPC workloads that need cross-zone resiliency, you can use the regional file share (RFS) profile, which is available in Beta for allowlisted accounts only. For more information about RFS performance tiers and capacity limits, see [Regional file shares overview](/docs/vpc?topic=vpc-file-storage-vpc-about#regional-file-storage-overview).
- **If you need dedicated, high-performance storage for a single pod** such as a self-managed database, use {{site.data.keyword.block_storage_is_short}} (VPC) or {{site.data.keyword.blockstorageshort}} (Classic). Block storage provides predictable IOPS and strong consistency, but is limited to ReadWriteOnce (RWO).
- **If you need to store large amounts of unstructured or semi-structured data** such as backups, media files, or static web content, use {{site.data.keyword.cos_full_notm}}. It scales automatically, is accessible across zones and regions, and supports both a file system mount and REST API access.
- **If you need persistent, highly available storage across multiple zones for stateful Kubernetes apps,** use Portworx or OpenShift Data Foundation. Both support multizone replication and all three Kubernetes access modes. OpenShift Data Foundation is available on OpenShift clusters only.
- **If your app requires a fully managed database** and you don't want to manage the database infrastructure yourself, use {{site.data.keyword.cloud_notm}} Databases. It provides regional availability by default and scales automatically when auto-scaling is configured.
- **If you need temporary data that you don't need after the pod or worker node is removed,** such as test data, caches, or logs, see [Non-persistent storage options](#storage-plan-non-persistent). Data in these options does not persist.

## Non-persistent storage options
{: #storage-plan-non-persistent}

You can use non-persistent storage options if your data is not required to be persistently stored or if you want to unit-test your app components.

| Characteristics | Inside the container | On the worker node's primary or secondary storage |
| --- | --- | --- |
| Multizone capable | No | No |
| Data types | All | All |
| Capacity | Limited to the available space on the worker node's secondary storage if present, otherwise on its primary storage (the OS disk). To limit the amount of storage that is consumed by your pod, use resource requests and limits for [ephemeral storage](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#local-ephemeral-storage){: external}. | For `emptyDir` with the default medium, limited to the available space on the same worker node storage as the container. For `hostPath`, limited to the available space on the disk that contains the configured path. To limit the amount of storage that is consumed by your pod, use resource requests and limits for [ephemeral storage](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#local-ephemeral-storage){: external}. |
| Data access pattern | Read and write operations of any frequency | Read and write operations of any frequency |
| Access | Via the container's local file system | Via [Kubernetes `hostPath`](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath){: external} for access to a path on the worker node's disk. Via [Kubernetes `emptyDir` volume](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir){: external} for access to the worker node storage that the container uses, or to memory when you set `medium: Memory`. |
| Performance | High | High with lower latency when you use SSD |
| Consistency | Strong | Strong |
| Resiliency | Low | Low |
| Availability | Tied to the container instance. Data is lost when the container is removed or replaced. | Specific to the worker node |
| Scalability | Difficult to extend as limited to the worker node's secondary storage capacity if present, otherwise its primary storage capacity | Difficult to extend as limited to the worker node's disk capacity |
| Durability | Data is lost when the container crashes or is removed. | Data in `hostPath` or `emptyDir` volumes is lost when the worker node is deleted, the worker node is reloaded or updated, the cluster is deleted, or the {{site.data.keyword.cloud_notm}} account reaches a suspended state. Data in an `emptyDir` volume is also removed when the assigned pod is permanently deleted from the worker node or the assigned pod is scheduled on another worker node. Data in a `hostPath` volume is not removed when a pod is rescheduled, but a pod on a different worker node can't access it because the data remains on the original node. |
| Common use cases | Local image cache or container logs | Setting up a high-performance local cache, accessing files from the worker node file system, or running unit tests. |
| Non-ideal use cases | Persistent data storage or sharing data between containers | Persistent data storage |
{: caption="Non-persistent storage options" caption-side="bottom"}

## Single zone cluster storage
{: #storage-plan-single-zone}

If you have a single zone cluster, you can choose between the following options in {{site.data.keyword.openshiftlong_notm}} that provide fast access to your data. For higher availability, use a storage option that is designed for geographically distributed data and, if possible for your requirements, create a multizone cluster.

### {{site.data.keyword.filestorage_short}}
{: #storage-plan-file-classic}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Setting up {{site.data.keyword.filestorage_short}}](/docs/openshift?topic=openshift-file_storage) |
| Ideal data types | All |
| Supported provisioning type | Dynamic and static |
| Data usage pattern | Random read/write operations, sequential read/write operations, or write-intensive workloads |
| Access | Via file system on mounted volume |
| Supported Kubernetes access modes | ReadWriteMany (RWX), ReadOnlyMany (ROX), ReadWriteOnce (RWO) |
| Performance | Predictable due to assigned IOPS and size. IOPS are shared between the pods that access the volume. |
| Consistency | Strong |
| Durability | High |
| Resiliency | Medium as specific to a data center. File storage server is clustered by IBM with redundant networking. |
| Availability | Medium as specific to a data center. |
| Scalability | Difficult to extend beyond the data center. You can't change an existing storage tier. |
| Encryption | At rest |
| Backup and recovery | Set up periodic snapshots, replicate snapshots, duplicate storage, back up data to {{site.data.keyword.cos_full_notm}}, or copy data to and from pod and containers. |
| Common use cases | Mass or single file storage or file sharing across a single zone cluster. |
| Non-ideal use cases | Multizone clusters or geographically distributed data. |
{: caption="File Storage for Classic characteristics" caption-side="bottom"}

### {{site.data.keyword.blockstorageshort}}
{: #storage-plan-block-classic}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Setting up {{site.data.keyword.blockstorageshort}}](/docs/openshift?topic=openshift-block_storage) |
| Ideal data types | All |
| Supported provisioning type | Dynamic and static |
| Data usage pattern | Random read/write operations, sequential read/write operations, or write-intensive workloads |
| Access | Via file system on mounted volume |
| Supported Kubernetes access modes | ReadWriteOnce (RWO) |
| Performance | Predictable due to assigned IOPS and size. IOPS are not shared between pods. |
| Consistency | Strong |
| Durability | High |
| Resiliency | Medium as specific to a data center. Block storage server is clustered by IBM with redundant networking. |
| Availability | Medium as specific to a data center. |
| Scalability | Difficult to extend beyond the data center. You can't change an existing storage tier. |
| Encryption | At rest |
| Backup and recovery | Set up periodic snapshots, replicate snapshots, duplicate storage, back up data to {{site.data.keyword.cos_full_notm}}, or copy data to and from pod and containers. |
| Common use cases | Stateful sets, backing storage when you run your own database, or high-performance access for single pods. |
| Non-ideal use cases | Multizone clusters, geographically distributed data, or sharing data across multiple app instances. |
{: caption="Block Storage for Classic characteristics" caption-side="bottom"}

### {{site.data.keyword.filestorage_vpc_short}}
{: #storage-plan-file-vpc}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Setting up {{site.data.keyword.filestorage_vpc_short}}](/docs/openshift?topic=openshift-storage-file-vpc-install) |
| Ideal data types | All |
| Supported provisioning type | Dynamic and static |
| Data usage pattern | Random read/write operations, sequential read/write operations, or write-intensive workloads |
| Access | Via file system on mounted volume |
| Supported Kubernetes access modes | ReadWriteMany (RWX), ReadWriteOnce (RWO) |
| Performance | Predictable due to assigned IOPS and size. IOPS are shared between pods that concurrently access the same volume. |
| Consistency | Strong |
| Durability | High |
| Resiliency | Medium for the dp2 profile (zone-specific). High for the RFS profile (cross-zone), which is available in Beta for allowlisted accounts only. |
| Availability | Medium as specific to a data center. |
| Scalability | Difficult to extend beyond the data center. You can't change an existing storage tier. |
| Encryption | IBM-managed encryption at rest by default. Also supports [customer-managed encryption at rest](/docs/openshift?topic=openshift-storage-file-vpc-apps#storage-file-kms) and [encryption in transit](/docs/openshift?topic=openshift-storage-file-vpc-eit). |
| Backup and recovery | Supports [snapshots](/docs/openshift?topic=openshift-vpc-volume-snapshot-file). You can also run `kubectl cp` to copy data to and from pod and containers. |
| Common use cases | Multizone clusters, mass or single file storage, file sharing across pods and worker nodes, stateful workloads requiring RWX access. |
| Non-ideal use cases | Write-intensive workloads requiring low-latency block access, geographically distributed data. |
{: caption="File Storage for VPC characteristics" caption-side="bottom"}

### {{site.data.keyword.block_storage_is_short}}
{: #storage-plan-block-vpc}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Setting up {{site.data.keyword.block_storage_is_short}}](/docs/openshift?topic=openshift-vpc-block) |
| Multizone capable | No. Data can't be shared across zones unless you implement your own data replication. |
| Ideal data types | All |
| Data usage pattern | Random read/write operations, sequential read/write operations, or write-intensive workloads |
| Access | Via file system on mounted volume |
| Supported Kubernetes access modes | ReadWriteOnce (RWO) |
| Performance | Predictable due to assigned IOPS and size. IOPS are not shared between pods. |
| Consistency | Strong |
| Durability | High |
| Resiliency | Medium as specific to a data center. Block storage server is clustered by IBM with redundant networking. |
| Availability | Medium as specific to a data center. |
| Scalability | Difficult to extend beyond the data center. You can't change an existing storage tier. |
| Encryption | [IBM-managed encryption](/docs/vpc?topic=vpc-block-storage-about#vpc-storage-encryption) at rest by default. Also supports [customer-managed encryption at rest](/docs/openshift?topic=openshift-vpc-block#vpc-block-encryption). |
| Backup and recovery | Set up periodic snapshots, replicate snapshots, duplicate storage, back up data to {{site.data.keyword.cos_full_notm}}, or copy data to and from pod and containers. |
| Common use cases | Stateful sets, backing storage when you run your own database, or high-performance access for single pods. |
| Non-ideal use cases | Multizone clusters, geographically distributed data, or sharing data across multiple app instances. |
{: caption="Block Storage for VPC characteristics" caption-side="bottom"}

## Multizone cluster storage
{: #storage-plan-multizone}

The following sections show the options that you have in {{site.data.keyword.openshiftlong_notm}} to permanently store your data in a multizone cluster and make your data highly available. You can use these options in a single zone cluster, but you might not get the high availability benefits that your app requires.

### {{site.data.keyword.cos_full_notm}}
{: #storage-plan-cos}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Setting up {{site.data.keyword.cos_full_notm}}](/docs/openshift?topic=openshift-storage-cos-understand) |
| Supported infrastructure providers | Classic, VPC, Satellite |
| Ideal data types | Semi-structured and unstructured data |
| Data usage pattern | Read-intensive workloads. Few or no write operations. |
| Access | Via file system on mounted volume (plug-in) or via REST API from your app |
| Supported Kubernetes access modes | ReadWriteMany (RWX), ReadOnlyMany (ROX) |
| Performance | High for read operations. |
| Consistency | Eventual |
| Durability | Very high as data slices are dispersed across a cluster of storage nodes. Every node stores only a part of the data. |
| Resiliency | Depends on the storage option: Cross Region (highest, data spread across several metropolitan areas), Regional (high, data spread across a single metropolitan area), Single Data Center (limited, data spread across multiple appliances within a single data center). |
| Availability | High for Cross Region and Regional options because data is accessible from multiple locations. Lower for Single Data Center. |
| Scalability | Scales automatically |
| Encryption | In transit and at rest |
| Backup and recovery | Data is automatically replicated across multiple nodes for high durability. For more information, see the SLA in the [{{site.data.keyword.cos_full_notm}} service terms](http://www.ibm.com/support/customer/csol/terms/?id=i126-7857&lc=en){: external}. |
| Common use cases | Geographically distributed data, static big data, static multimedia content, web apps, backups, archives, stateful sets. |
| Non-ideal use cases | Write-intensive workloads, random write operations, incremental data updates, or transaction databases. |
{: caption="IBM Cloud Object Storage characteristics" caption-side="bottom"}

### Portworx
{: #storage-plan-portworx}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Setting up Portworx](/docs/openshift?topic=openshift-storage_portworx_about) |
| Supported infrastructure providers | Classic, VPC, Satellite |
| Ideal data types | Persistent application data, including databases, stateful applications, and container workloads. |
| Data usage pattern | Read-intensive and write-intensive workloads, depending on the storage configuration and performance requirements. |
| Access | Through Kubernetes PersistentVolumeClaims (PVCs), with volumes mounted as block devices or file systems, depending on the volume configuration. |
| Supported Kubernetes access modes | ReadWriteOnce (RWO), ReadWriteMany (RWX). Support for other access modes depends on the volume type and configuration. |
| Performance | Depends on the underlying storage hardware, I/O profile, replication factor, and workload. Storage classes can be configured to meet application performance requirements. |
| Consistency | Depends on the volume type and storage configuration. |
| Durability | Data replication across storage nodes can improve resilience to node or disk failures. The protection level depends on the replication factor and replica placement. |
| Resiliency | Depends on replication settings, replica placement, cluster topology, and infrastructure availability. |
| Availability | High availability can be achieved through appropriate replication and infrastructure configuration. |
| Scalability | Capacity can be expanded by adding storage resources and resizing volumes, subject to the supported configuration and available capacity. |
| Encryption | Supports volume encryption and bring-your-own-key (BYOK) capabilities in supported configurations. |
| Backup and recovery | Use Portworx snapshots and supported backup solutions to protect and recover persistent volumes. Replication alone does not replace backup. For more information, see [Create and use local snapshots](https://docs.portworx.com/portworx-enterprise/operations/create-snapshots){: external}. |
| Common use cases | Stateful Kubernetes applications, databases, enterprise applications, and workloads requiring persistent or shared storage. |
| Non-ideal use cases | Workloads with performance requirements that cannot be met by the available storage configuration. Benchmark and validate demanding random-write and transactional workloads before deployment. |
{: caption="Portworx characteristics" caption-side="bottom"}



### OpenShift Data Foundation
{: #storage-plan-odf}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Deploying OpenShift Data Foundation](/docs/openshift?topic=openshift-ocs-storage-prep#odf-deploy-options) |
| Supported infrastructure providers | Classic, VPC, Satellite |
| Ideal data types | Any |
| Data usage pattern | Write-intensive workloads. Random read and write operations. Sequential read and write operations. |
| Access | All |
| Performance | Close to bare metal performance for sequential read and write operations when you use SDS machines. Create a storage layer based on the storage class performance (IOPS) that you need. |
| Consistency | Strong |
| Durability | High. ODF uses data replication across multiple OSDs to provide protection against disk and node failures. The default replica configuration commonly maintains three copies of data. |
| Resiliency | High when ODF is deployed across three failure domains or zones and storage is replicated across them. Resiliency is lower when the deployment is confined to a single zone. |
| Availability | High when storage is distributed across multiple worker nodes or failure domains, allowing the system to tolerate node or disk failures. |
| Scalability | Increase volume capacity by resizing the volume, subject to the storage class and available capacity. To increase overall storage capacity, add OSD or storage nodes or additional storage capacity. Capacity must be monitored by the user. |
| Encryption | Bring your own key with {{site.data.keyword.keymanagementservicelong_notm}} or HPCS. In transit and at rest. |
| Backup and recovery | ODF backup and recovery can be done using the [OpenShift API for Data Protection (OADP)](https://access.redhat.com/articles/5456281){: external} operator, which integrates with Velero for application-level data protection, and Ceph or NooBaa mirroring for disaster recovery. |
| Common use cases | Write-intensive workloads, OpenShift stateful applications, databases, workloads requiring shared or block storage across multiple zones. |
| Non-ideal use cases | Single-zone clusters where cross-zone replication is not needed. |
{: caption="Red Hat OpenShift Data Foundation characteristics" caption-side="bottom"}



### {{site.data.keyword.cloud_notm}} Databases
{: #storage-plan-databases}

| Characteristics | Description |
| --- | --- |
| Deployment guide | [Connect a Cloud Databases deployment to an IBM Cloud Kubernetes Service application](/docs/cloud-databases?topic=cloud-databases-tutorial-k8s-app) |
| Supported infrastructure providers | Classic, VPC, Satellite |
| Ideal data types | Depends on the DBaaS |
| Data usage pattern | Read/write-intensive workloads |
| Access | Via respective database API from your app. |
| Supported Kubernetes access modes | N/A as accessed from the app directly. |
| Performance | High if deployed to the same region as your app. |
| Consistency | Depends on the DBaaS |
| Durability | High |
| Resiliency | Depends on the DBaaS and your setup. |
| Availability | Database instances are deployed with regional availability by default. |
| Scalability | Scales automatically if auto-scaling is configured. |
| Encryption | At rest and in-flight |
| Backup and recovery | Depends on the DBaaS |
| Common use cases | Multizone clusters, relational and non-relational databases, or geographically distributed data. |
| Non-ideal use cases | Apps that are designed to write to a file system. |
{: caption="IBM Cloud Databases characteristics" caption-side="bottom"}

## Next steps
{: #plan-document-next}

To continue the planning process, [document your environment architecture](/docs/openshift?topic=openshift-document-environment).
