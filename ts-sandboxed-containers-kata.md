---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: kata runtime class, sandboxed containers, bare metal, troubleshooting

subcollection: openshift
content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why do pods that use the `kata` runtime class fail to start?
{: #ts-sandboxed-containers-kata}
{: support}

Pods that use the `kata` runtime class stay in the `ContainerCreating` state on a bare metal worker.
{: tsSymptoms}

The node label shows `installed`, but the worker is not ready to run the pods. In operators earlier than 1.14, the install does not always restart CRI-O and does not build the guest image on {{site.data.keyword.openshiftlong_notm}} workers.
{: tsCauses}

Find the pod event that matches your problem, then follow the fix.
{: tsResolve}

1. Get the pod events.

    ```sh
    oc describe pod POD_NAME
    ```
    {: pre}

1. Match the event to a cause.

    | Pod event | Cause | Fix |
    |---|---|---|
    | `failed to find runtime handler kata from runtime list` | CRI-O did not load the `kata` runtime. | [Restart CRI-O on the worker](/docs/openshift?topic=openshift-faqs#conf-cont-kata-crio). |
    | `file /var/cache/kata-containers/osbuilder-images/kata.kernel does not exist` | The guest image was not built. | [Build the guest image on the worker](/docs/openshift?topic=openshift-faqs#conf-cont-kata-initrd). |
    | `runtimeclass "kata-remote" not found` | The pod manifest asks for the peer pod runtime class, which is not created when `enablePeerPods` is `false`. | Set `runtimeClassName: kata` in the pod manifest. |
    {: caption="Pod events and fixes" caption-side="bottom"}

1. If you use operator 1.14 or later and see either of the first two events, the install did not complete as expected. Use the same workarounds to recover, and report the problem to support.

1. List the install pods and note the name of the pod on the worker that runs the failing pod. The `NODE` column shows the worker. In the following command, replace `<RPM_INSTALL_POD>` with that pod name. This pod is different from the failing pod in step 1.

    ```sh
    oc get pods -n openshift-sandboxed-containers-operator -o wide | grep osc-rpm-install
    ```
    {: pre}

1. Check the install pod log for the guest image build error.

    ```sh
    oc logs -n openshift-sandboxed-containers-operator <RPM_INSTALL_POD> -c kata-install --previous
    ```
    {: pre}

    A line that ends with `kata-agent is not installed` confirms the guest image build failed.

1. Check the operator logs and events.

    ```sh
    oc logs -n openshift-sandboxed-containers-operator deploy/controller-manager
    oc get events -n openshift-sandboxed-containers-operator --sort-by=.lastTimestamp
    ```
    {: pre}

The guest image is tied to the worker's kernel version. After you update, reboot onto a new kernel, or replace a worker, build the guest image again if pods fail with the `kata.kernel does not exist` event.
{: note}
