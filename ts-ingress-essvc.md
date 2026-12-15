---

copyright:
  years: 2022, 2026
lastupdated: "2026-12-15"


keywords: openshift, ingress, alb, essvc, secrets manager, crn mismatch, ingress status

subcollection: openshift

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}



# Ingress error: ESSVC
{: #ts-ingress-essvc}
{: troubleshoot}
{: support}

[Virtual Private Cloud]{: tag-vpc} [Classic infrastructure]{: tag-classic-inf} [{{site.data.keyword.satelliteshort}}]{: tag-satellite}

Resolve Ingress ESSVC (Exposed Service Set Virtual Cluster) errors when secrets in multiple namespaces reference different Secrets Manager CRNs.
{: shortdesc}


When you check the status of your cluster's Ingress components by running the `ibmcloud oc ingress status-report get` command, you see an error similar to the following example.
{: tsSymptoms}

```sh
The CRN does not match the default secret with the same domain (ESSVC).
```
{: screen}

There are secrets in multiple namespaces for the same domain in your cluster but they reference different {{site.data.keyword.secrets-manager_full_notm}} CRNs.
{: tsCauses}

Ensure all secrets that share the same domain have the same CRN.
{: tsResolve}

1. View all the Ingress secrets for your cluster by running the following command.

    ```sh
    ibmcloud oc ingress secret ls --show-crn
    ```
    {: pre}

1. In the output, ensure that secrets that have the same domain also have the same CRN. For secrets that have a different CRN, update them with the correct CRN by running the following command.
    ```sh
    ibmcloud oc ingress secret update -c <cluster> --name <secret_name> --namespace <secret_namespace> --cert-crn <new_crn>
    ```
    {: pre}

    To find the correct CRN for the {{site.data.keyword.openshiftlong_notm}} managed domains look for the secret in the `openshift-ingress`, or `ibm-cert-store` namespaces.
    {: tip}


1. If the issue persists, contact support. Open a [support case](/docs/support?topic=support-using-avatar). In the case details, be sure to include any relevant log files, error messages, or command outputs.
