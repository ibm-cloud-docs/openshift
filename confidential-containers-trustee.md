---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: confidential containers, trustee, key broker service, attestation, peer pods, kata-remote

subcollection: openshift

---


{{site.data.keyword.attribute-definition-list}}

# Setting up Red Hat build of Trustee for confidential containers
{: #confidential-containers-trustee}

Install the Red Hat build of Trustee operator on an {{site.data.keyword.openshiftlong_notm}} cluster, and use it to give secrets to confidential containers that run as peer pods.
{: shortdesc}

This topic applies only to pods that use the `kata-remote` runtime class.
{: note}

A trustee checks the attestation evidence from a pod VM and, if the evidence is valid, releases secrets to the workload. In this topic you create a trustee with the `TrusteeConfig` resource, store one secret in it, and read that secret from a confidential container.

The trustee must run in a trusted place, not in the same cluster as the workloads that it protects. Use a separate cluster that you control. The cluster that runs your peer pods only needs to reach the address of the trustee.
{: important}

## Before you begin
{: #trustee-prereqs}

- Set up confidential containers with peer pods, and run a pod successfully. See [Creating confidential containers with peer pods](/docs/openshift?topic=openshift-confidential-containers).
- Have a second {{site.data.keyword.redhat_openshift_notm}} cluster for the trustee. The peer pod VMs must be able to reach the public route of this cluster over HTTPS.
- Log in to the trustee cluster with the `oc` CLI as a cluster administrator.
- Check which version of the Red Hat build of Trustee operator matches your OpenShift sandboxed containers operator version. See the [Red Hat Operator Update Information Checker](https://access.redhat.com/labs/ocpouic/).

## Step 1: Install the operator
{: #trustee-install-operator}

1. Save the following as `trustee-operator.yaml`. The `targetNamespaces` setting is required. Without it, the operator installation fails with an `UnsupportedOperatorGroup` error.

    ```yaml
    apiVersion: v1
    kind: Namespace
    metadata:
      name: trustee-operator-system
    ---
    apiVersion: operators.coreos.com/v1
    kind: OperatorGroup
    metadata:
      name: trustee-operator-group
      namespace: trustee-operator-system
    spec:
      targetNamespaces:
      - trustee-operator-system
    ---
    apiVersion: operators.coreos.com/v1alpha1
    kind: Subscription
    metadata:
      name: trustee-operator
      namespace: trustee-operator-system
    spec:
      channel: stable
      name: trustee-operator
      source: redhat-operators
      sourceNamespace: openshift-marketplace
      installPlanApproval: Automatic
    ```
    {: codeblock}

1. Apply the file.

    ```sh
    oc apply -f trustee-operator.yaml
    ```
    {: pre}

1. Wait until the operator shows the `Succeeded` phase.

    ```sh
    oc get csv -n trustee-operator-system
    ```
    {: pre}

    If the phase is `Failed` because the OperatorGroup was wrong, delete the Subscription and its install plan, and then apply the file again. Deleting the CSV alone does not fix it.
    {: tip}

## Step 2: Create the trustee
{: #trustee-create}

1. Save the following as `trusteeconfig.yaml`.

    ```yaml
    apiVersion: confidentialcontainers.org/v1alpha1
    kind: TrusteeConfig
    metadata:
      name: trustee
      namespace: trustee-operator-system
    spec:
      profileType: Permissive
      kbsServiceType: ClusterIP
    ```
    {: codeblock}

    The `Permissive` profile accepts any pod VM that sends valid Intel TDX hardware evidence. It does not check which image the VM runs. Use it to set up and test. To check VM measurements before you release secrets, see [Restricting which pods get secrets](#trustee-enforce).
    {: important}

1. Apply the file.

    ```sh
    oc apply -f trusteeconfig.yaml
    ```
    {: pre}

1. Wait until the trustee is ready. The command returns `true` after about a minute.

    ```sh
    oc get trusteeconfig trustee -n trustee-operator-system -o jsonpath='{.status.isReady}'
    ```
    {: pre}

    The operator creates the key broker service pod, a service, and a route named `kbs-route`. You do not create these yourself.

1. Get the address of the route. You need it in [Step 4](#trustee-initdata).

    ```sh
    oc get route kbs-route -n trustee-operator-system -o jsonpath='{.spec.host}'
    ```
    {: pre}

    The route uses the certificate of the cluster ingress, which has a full, valid certificate chain from a certificate authority (CA) that the pod VMs trust. This is why the steps in this topic work without any certificate setup. If you replace this certificate or put your own in front of the trustee, see [The trustee needs a full, valid certificate chain](#trustee-certificate).
    {: note}

## Step 3: Add a secret
{: #trustee-add-secret}

1. Save the following as `kbsres1.yaml`. Replace `<SECRET_VALUE>` with the value that your workload needs.

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: kbsres1
      namespace: trustee-operator-system
    type: Opaque
    stringData:
      key1: <SECRET_VALUE>
    ```
    {: codeblock}

1. Apply the file.

    ```sh
    oc apply -f kbsres1.yaml
    ```
    {: pre}

1. Edit the trustee configuration that the operator created.

    ```sh
    oc edit kbsconfig trustee-kbs-config -n trustee-operator-system
    ```
    {: pre}

1. Add `kbsres1` to the `kbsSecretResources` list, and save. Keep the entries that are already in the list.

    ```yaml
    spec:
      kbsSecretResources:
      - attestation-status
      - kbsres1
    ```
    {: codeblock}

    The operator keeps this list when it updates the trustee. Other settings in this resource are managed by the operator, and your changes to them are overwritten.
    {: note}

1. Wait for the key broker service pod to restart and become `Ready`.

    ```sh
    oc get pods -n trustee-operator-system
    ```
    {: pre}

If you change the value of a secret later, delete the key broker service pod so that the new value is picked up. The operator re-creates the pod.
{: tip}

## Step 4: Point the peer pods at the trustee
{: #trustee-initdata}

Follow [Step 7: Configure a trust authority](/docs/openshift?topic=openshift-confidential-containers#trustee) in the peer pod topic to create `initdata.toml` and update the `peer-pods-cm` ConfigMap on your workload cluster, with these values:

- In `initdata.toml`, replace all three occurrences of `<TRUSTEE_ENDPOINT>` with `https://<ROUTE_ADDRESS>`, where `<ROUTE_ADDRESS>` is the route host from [Step 2](#trustee-create).
- Use the route address, not the cluster-internal service address. Peer pod VMs cannot resolve cluster-internal addresses.

Changing the `peer-pods-cm` ConfigMap restarts the Cloud API Adapter. Delete your running peer pods first. Pods that already exist keep their old `INITDATA`, so create new pods after you make the change.
{: important}

## Step 5: Verify
{: #trustee-verify}

1. Create a pod that uses the `kata-remote` runtime class. See [Run a confidential container workload](/docs/openshift?topic=openshift-confidential-containers#run-workload).

1. Read the secret from inside the container.

    ```sh
    oc exec -it <POD_NAME> -- curl -s http://127.0.0.1:8006/cdh/resource/default/kbsres1/key1
    ```
    {: pre}

    The output is the value of `<SECRET_VALUE>`.

    Run this command inside the container. A request from the pod VM host does not carry the attestation evidence of the confidential container and fails.
    {: note}

1. On the trustee cluster, the key broker service log shows a successful attestation and a `200` response for the secret.

    ```sh
    oc logs -n trustee-operator-system deploy/trustee-deployment
    ```
    {: pre}

## The trustee needs a full, valid certificate chain
{: #trustee-certificate}

Confidential containers can talk to a trustee over HTTP, which is not encrypted. Do not use HTTP in production. When you use HTTPS, the pod VM must be able to validate the certificate of the trustee all the way to a trusted root CA. A certificate without a full, valid chain is not accepted. If validation fails, attestation fails and the pod gets no secrets.

The route that the operator creates passes this check because the cluster ingress certificate comes with a full chain from a CA that the pod VM already trusts. A certificate that you generate yourself, or one that is missing its intermediate certificates, does not.

If you use your own certificate for the trustee, for example a self-signed certificate or one from a private CA, do all of the following.

- Create the certificate with the trustee route host name in its subject alternative names (SANs).
- Make the certificate file the full chain: the server certificate first, followed by every intermediate certificate. Include the root CA certificate in the certificate file that you give to the pod VMs.
- Store the key and the certificate in the trustee, and serve them from the trustee (for example, with a passthrough route). Do not terminate TLS with a different certificate in front of it.
- Add the CA certificate to the `INITDATA` of the peer pods in every place that has a `url`, so that the pod VM trusts it. Use the `cert` setting in the `[token_configs.kbs]` section of `aa.toml`, and the `kbs_cert` setting in the `[kbc]` section of `cdh.toml`.
- Create new pods after you change `INITDATA`. Existing pods keep the old value.

The most common cause of a failure is a certificate without its chain, or a chain that is configured on the trustee but not in the `INITDATA` of the peer pods. Both sides must match.
{: important}

## Restricting which pods get secrets
{: #trustee-enforce}

With the `Permissive` profile, any valid Intel TDX pod VM can read every secret in the trustee. For production use, add reference values for your peer pod image so that the trustee releases secrets only to VMs that run the image that you expect. This topic does not cover that configuration. See the [Red Hat build of Trustee documentation](https://docs.redhat.com/en/documentation/red_hat_build_of_trustee/) for the `Restricted` profile, reference values, and policies.

## Troubleshooting
{: #trustee-troubleshooting}

| Symptom | Cause | What to do |
|---|---|---|
| The operator shows `UnsupportedOperatorGroup`. | The OperatorGroup has no `targetNamespaces`. | Correct the OperatorGroup. Delete the Subscription and its install plan, and apply the file again. |
| The `TrusteeConfig` does not become ready. | The key broker service pod is not `Ready`. | Check the pod events and the pod log in the `trustee-operator-system` namespace. |
| The `curl` command returns `Get Resource failed`. | The trustee refused the request, or the secret is not available. | Check the key broker service log. `resource not found` means that the secret is not in `kbsSecretResources`, or the pod was not restarted after you added it. |
| The `curl` command returns a `KbsResponseDeserializationFailed` error. | The route in front of the trustee rejects the large attestation token. | Ask the administrator of the trustee cluster to raise `headerBufferBytes` on the IngressController. |
| Attestation fails with a TLS or certificate error. | The pod VM cannot validate the certificate of the trustee. The certificate is self-signed, is missing intermediate certificates, does not list the route host name in its SANs, or its CA is not in `INITDATA`. | See [The trustee needs a full, valid certificate chain](#trustee-certificate). |
| The pod cannot reach the trustee. | `INITDATA` uses a cluster-internal address. | Use `https://<ROUTE_ADDRESS>` in `INITDATA`, then create new pods. |
{: caption="Trustee troubleshooting"}
