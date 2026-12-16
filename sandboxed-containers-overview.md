---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: sandboxed containers, confidential containers, peer pods, TDX, kata, kata-remote, bare metal, pod isolation

subcollection: openshift

---


{{site.data.keyword.attribute-definition-list}}

# Choosing how to run sandboxed containers
{: #sandboxed-containers-overview}

Sandboxed containers run each pod in its own virtual machine (VM) instead of sharing the worker's kernel. On {{site.data.keyword.openshiftlong_notm}}, the OpenShift sandboxed containers operator can run those VMs in two places. Start with what you need, then follow the matching topic.
{: shortdesc}

## Which option do I need?
{: #sandboxed-containers-choose}

| If you need | Choose | Runtime class | Follow this topic |
|---|---|---|---|
| The strongest protection: hardware-encrypted memory that even the host cannot read, and hardware-verified attestation, so that secrets are released only to workloads that pass your attestation policies | Confidential containers with Intel Trust Domain Extensions (TDX) | `kata-remote` | [Creating confidential containers with peer pods](/docs/openshift?topic=openshift-confidential-containers) |
| VM isolation for each pod, without Intel TDX and without hardware-verified attestation, and you already run bare metal workers | Pods in VMs on bare metal workers | `kata` | [Running pods in VMs on bare metal workers with the kata runtime class](/docs/openshift?topic=openshift-sandboxed-containers-kata) |
{: caption="Sandboxed container options on Red Hat OpenShift on IBM Cloud" caption-side="bottom"}

If you are not sure, choose confidential containers. They give the strongest security and do not depend on your worker type.
{: tip}

## How do the options differ?
{: #sandboxed-containers-compare}

| | Confidential containers with Intel TDX | Pods in VMs on bare metal workers |
|---|---|---|
| Runtime class | `kata-remote` | `kata` |
| Where the pod VM runs | In a separate Intel TDX virtual server instance (VSI) that the operator creates for each pod. These pods are called peer pods. | On the bare metal worker itself |
| Hardware-encrypted memory | Yes | No |
| Hardware-verified attestation | Yes. The pod VM provides Intel TDX evidence. A trustee verifies the evidence, and can use an external attestation service such as Intel Trust Authority, before it releases secrets. | No. You can run a trustee and write policies, but there is no TDX evidence for the trustee to verify, so policies cannot depend on attestation. |
| Worker nodes | Any worker type. The pod VM does not run on the worker. | Bare metal workers only |
| Extra setup | API key or trusted profile, peer pod image, optional SSH key, trustee | None. A trustee is optional. |
| Extra cost | Standard VSI charges for each running pod | None beyond the bare metal worker |
{: caption="Comparison of sandboxed container options" caption-side="bottom"}

## Why do I need a bare metal worker for the `kata` runtime class?
{: #sandboxed-containers-why-bm}

With the `kata` runtime class, the pod VM runs on the worker, so the worker itself must run VMs. {{site.data.keyword.cloud_notm}} virtual servers do not support nested virtualization, which means a virtual server worker cannot run a VM inside it. Bare metal workers can. If your cluster has only virtual server workers, use confidential containers with Intel TDX, where the pod VM runs in its own virtual server instead of on the worker.

## Which operator version do I need?
{: #sandboxed-containers-version}

Install the latest operator version that supports your cluster's OpenShift version. For the OpenShift versions that each operator release supports, refer to Red Hat's [Operator Update Information Checker](https://access.redhat.com/labs/ocpouic/?operator=sandboxed-containers-operator). {{site.data.keyword.openshiftlong_notm}} does not maintain its own list.

To see the installed version, run the following command.

```sh
oc get csv -n openshift-sandboxed-containers-operator
```
{: pre}

The `sandboxed-containers-operator` row shows the version. With the `kata` runtime class on operators earlier than 1.14, you might need to complete two workarounds after the install. Operator 1.14 and later handle both automatically. See [Running pods in VMs on bare metal workers with the kata runtime class](/docs/openshift?topic=openshift-sandboxed-containers-kata).

## How do I check which runtime class a pod uses?
{: #sandboxed-containers-runtimeclass}

```sh
oc get pods -A -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,RUNTIME:.spec.runtimeClassName | grep -E 'kata'
```
{: pre}

Pods that show `kata` run in a VM on a bare metal worker. Pods that show `kata-remote` run in a peer pod VSI.

## Where do I get help?
{: #sandboxed-containers-help}

- For problems with pods that use `kata`, see [Troubleshooting pods that use the kata runtime class](/docs/openshift?topic=openshift-ts-sandboxed-containers-kata).
- For problems with peer pods, see [Troubleshooting confidential containers](/docs/openshift?topic=openshift-ts-confidential-containers).
- For cost, support, and peer pod limits, see the [FAQ](/docs/openshift?topic=openshift-faqs#conf-cont-cost).
