---

copyright:
  years: 2014, 2026
lastupdated: "2026-12-15"


keywords: openshift, classic, bare metal, instance id, worker node, reload worker, hardware replacement

subcollection: openshift

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}





# Classic: Why is the bare metal instance ID inconsistent with worker records?
{: #bm_machine_id}
{: support}

Troubleshoot and resolve inconsistent bare metal worker node instance ID errors in your Classic cluster after hardware servicing or replacement.
{: shortdesc}



[Classic infrastructure]{: tag-classic-inf}



When you use `ibmcloud oc worker` commands with your bare metal worker node, you see a message similar to the following.
{: tsSymptoms}

```sh
The worker node instance ID changed. Reload the worker node if bare metal hardware was serviced.
```
{: screen}


The machine ID can become inconsistent with the {{site.data.keyword.openshiftlong_notm}} worker record when the machine experiences hardware issues. When IBM Cloud infrastructure resolves this issue, a component can change within the system that the service does not identify.
{: tsCauses}

For {{site.data.keyword.openshiftlong_notm}} to re-identify the machine, [reload the bare metal worker node](/docs/openshift?topic=openshift-kubernetes-service-cli#worker-reload-cli). Note that reloading also updates the machine's patch version. For more information, see the [{{site.data.keyword.openshiftshort}} version information](/docs/openshift?topic=openshift-openshift_versions).
{: tsResolve}

You can also [delete the bare metal worker node](/docs/openshift?topic=openshift-kubernetes-service-cli#cluster-rm-cli). Remember that bare metal instances are billed monthly.
