---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: confidential containers, image signing, cosign, image policy, peer pods, kata-remote

subcollection: openshift

---


{{site.data.keyword.attribute-definition-list}}

# Enforcing signed container images in confidential containers
{: #confidential-containers-image-signing}

Make sure that only container images that you signed can run in confidential containers with peer pods. When a pod that uses the `kata-remote` runtime class is created, the pod VM checks the image signature. If the image has no valid signature from your key, the container is not created and the pod shows a `CreateContainerError` status.
{: shortdesc}

This topic applies only to pods that use the `kata-remote` runtime class.
{: note}

To enforce signed images, you complete the following tasks.
1. Create a signing key and sign your images.
1. Add an image policy that contains your public key to the INITDATA of the peer pods. The INITDATA is configuration that the operator gives to every peer pod VM. It is stored in the `peer-pods-cm` ConfigMap.
1. Test the policy with a pod, and then apply it to the cluster.
1. Block pods from overriding the policy.

## Before you begin
{: #image-signing-prereqs}

- Set up confidential containers with peer pods, and run a pod successfully **without** image signing. See [Creating confidential containers with peer pods](/docs/openshift?topic=openshift-confidential-containers).
- Use the latest peer pod image. See [Import the peer pod image](/docs/openshift?topic=openshift-confidential-containers#peer-pod-image).
- Use a registry that the pod VMs can reach from the VPC subnet of your peer pods, and a pull secret for it on the service account that your workloads use. The VM uses the pull secret to pull both the image and its signature. To use the OpenShift internal registry, see [Using the OpenShift internal registry](#image-signing-internal-registry).
- Set the `INITDATA` value of the `peer-pods-cm` ConfigMap, for example by configuring a trust authority in [Step 7](/docs/openshift?topic=openshift-confidential-containers#trustee) of the peer pod topic. The image policy is added to that value.
- Install `cosign` and `skopeo` on your workstation.
- Log in to your cluster with the `oc` CLI as a cluster administrator.

## Step 1: Create the signing key pair
{: #image-signing-key}

1. Generate the key pair.

    ```sh
    cosign generate-key-pair
    ```
    {: pre}

    Enter a passphrase when prompted. The command writes `cosign.key`, which is the private key, and `cosign.pub`, which is the public key. The default key type, ECDSA P-256, is the supported type.

1. Store `cosign.key` in your CI secret store or a hardware security module. Never commit it and never store it in the cluster. Only the public key goes to the cluster.

## Step 2: Sign your images
{: #image-signing-sign}

Newer versions of `cosign` write signatures in a bundle format by default. The pod VM does not find that format and rejects even a correctly signed image. Sign with the legacy layout, as in the following steps.

1. Get the digest of the image. Always sign the digest, not a tag.

    ```sh
    skopeo inspect --override-os linux --override-arch amd64 --format '{{.Digest}}' docker://<REGISTRY_PATH>/<IMAGE>:<TAG>
    ```
    {: pre}

    For a multi-architecture image, sign the digest of the index that you deploy.

1. Sign the image.

    ```sh
    cosign sign --yes --key cosign.key --new-bundle-format=false --use-signing-config=false <REGISTRY_PATH>/<IMAGE>@<DIGEST>
    ```
    {: pre}

    If your `cosign` version does not accept the two extra flags, remove them. Earlier versions use the legacy layout by default.

1. Verify the signature, and verify that a tag that ends in `.sig` exists.

    ```sh
    cosign verify --key cosign.pub <REGISTRY_PATH>/<IMAGE>@<DIGEST>
    skopeo list-tags docker://<REGISTRY_PATH>/<IMAGE>
    ```
    {: pre}

A signature covers one digest. When you push new content, sign the new digest. Sign images in your CI pipeline.

## Step 3: Add the image policy to the INITDATA
{: #image-signing-initdata}

1. Save the current INITDATA, and decode it into a file that you can edit. Keep the `initdata.orig.b64` file. You use it to turn enforcement off again.

    ```sh
    oc get cm peer-pods-cm -n openshift-sandboxed-containers-operator -o jsonpath='{.data.INITDATA}' > initdata.orig.b64
    base64 --decode < initdata.orig.b64 | gunzip > initdata.toml
    ```
    {: pre}

    If the `initdata.toml` file is empty, the `INITDATA` value is not set. Complete the [Before you begin](#image-signing-prereqs) step first.

1. Print your public key on one line.

    ```sh
    awk '{printf "%s\\n", $0}' cosign.pub
    ```
    {: pre}

    The output starts with `-----BEGIN PUBLIC KEY-----\n` and ends with `-----END PUBLIC KEY-----\n`.

1. Open `initdata.toml` in a text editor. The file has several parts, such as `"aa.toml"` and `"policy.rego"`, and sometimes `"cdh.toml"`. Add the following `[image]` lines, and change nothing else. Replace `<REGISTRY_PATH>` with the registry and namespace of your images, such as `icr.io/my-namespace`, and `<PUBLIC_KEY>` with the output of the previous step.

    ```toml
    [image]
    image_security_policy = '{"default":[{"type":"reject"}],"transports":{"docker":{"<REGISTRY_PATH>":[{"type":"sigstoreSigned","keyData":"<PUBLIC_KEY>"}]}}}'
    ```
    {: codeblock}

    Where you add the lines depends on your INITDATA.
    - **The file has a `"cdh.toml"` part:** Add the lines at the end of that part, directly above the closing `'''`.
    - **The file has no `"cdh.toml"` part:** Add the following complete part directly above the `"policy.rego"` line.

        ```toml
        "cdh.toml" = '''
        socket = 'unix:///run/confidential-containers/cdh.sock'
        credentials = []

        [kbc]
        name = "cc_kbc"
        url = ""

        [image]
        image_security_policy = '{"default":[{"type":"reject"}],"transports":{"docker":{"<REGISTRY_PATH>":[{"type":"sigstoreSigned","keyData":"<PUBLIC_KEY>"}]}}}'
        '''

        ```
        {: codeblock}

    Keep the policy on a single line inside single quotes. Do not use `'''` around the policy. The `cdh.toml` part is already a `'''` string, and a second `'''` inside it ends the part early. The pod then fails to start with the error `parsing initdata annotation failed`.
    {: important}

1. Compress and encode the file. The command writes the result to `initdata.b64`.

    ```sh
    gzip -n -c initdata.toml | base64 | tr -d '\n' > initdata.b64
    ```
    {: pre}

What the policy does:
- `"default":[{"type":"reject"}]` rejects every image that no other rule matches.
- The rule for `<REGISTRY_PATH>` allows only images that carry a valid signature from your key. It covers every repository under that path. A rule for a longer path, such as `icr.io/my-namespace/team`, takes precedence over a rule for a shorter path.
- To allow an unsigned image, such as a public base image, add its repository to `docker` with `[{"type":"insecureAcceptAnything"}]`. Each entry is an exception to the policy, so add them with care.

## Step 4: Test the policy with one pod
{: #image-signing-test}

Test the policy on single pods before you change the cluster. A pod annotation overrides the cluster-wide INITDATA for that pod only. The test changes nothing shared. Run it before you apply the admission policy in [Step 6](#image-signing-lock), which denies pods that set this annotation.

1. Create one pod with a signed image and one pod with an unsigned image. To get an unsigned image, copy any small image to your registry without signing it.

    ```sh
    oc run sigtest-signed --restart=Never --image-pull-policy=Always --image=<REGISTRY_PATH>/<SIGNED_IMAGE>:<TAG> \
      --annotations="io.katacontainers.config.hypervisor.cc_init_data=$(cat initdata.b64)" \
      --overrides='{"spec":{"runtimeClassName":"kata-remote"}}'

    oc run sigtest-unsigned --restart=Never --image-pull-policy=Always --image=<REGISTRY_PATH>/<UNSIGNED_IMAGE>:<TAG> \
      --annotations="io.katacontainers.config.hypervisor.cc_init_data=$(cat initdata.b64)" \
      --overrides='{"spec":{"runtimeClassName":"kata-remote"}}'
    ```
    {: pre}

1. Wait about 3 minutes, because each peer pod starts a VM. Allow up to 7 minutes. A pod can briefly show `ContainerCreating` or an image pull back-off and then recover. Then check the pods.

    ```sh
    oc get pods sigtest-signed sigtest-unsigned
    oc get pod sigtest-unsigned -o jsonpath='{.status.containerStatuses[0].state.waiting.message}'
    ```
    {: pre}

    | Pod | Expected result |
    |---|---|
    | `sigtest-signed` | `Running` |
    | `sigtest-unsigned` | `CreateContainerError` with `Image policy rejected: Denied by policy: rejected by sigstoreSigned rule` |
    {: caption="Expected results" caption-side="bottom"}

1. Delete the test pods.

    ```sh
    oc delete pod sigtest-signed sigtest-unsigned
    ```
    {: pre}

If the signed pod does not run, see [Troubleshooting](#image-signing-ts) before you continue.

## Step 5: Enforce signed images in the cluster
{: #image-signing-enable}

Before you enforce the policy, list the images that your `kata-remote` workloads use. Sign each image, and make sure that a policy rule covers its repository. Any image that no rule covers is rejected.

```sh
oc get pods -A -o jsonpath='{range .items[?(@.spec.runtimeClassName=="kata-remote")]}{.metadata.namespace}/{.metadata.name}{"  "}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```
{: pre}

To introduce the policy gradually, first set `"default"` to `[{"type":"insecureAcceptAnything"}]`. Only the repositories with a `sigstoreSigned` rule are then checked. Change `"default"` back to `reject` when your list is complete.
{: tip}

1. Apply the new INITDATA.

    ```sh
    oc set data cm/peer-pods-cm -n openshift-sandboxed-containers-operator --from-file=INITDATA=initdata.b64
    ```
    {: pre}

1. Restart the Cloud API Adaptor pods so that they read the new value. Delete the pods, and the daemon set re-creates them.

    ```sh
    oc delete pod -n openshift-sandboxed-containers-operator -l name=osc-caa-ds --wait=true
    oc wait -n openshift-sandboxed-containers-operator --for=condition=Ready pod -l name=osc-caa-ds --timeout=300s
    ```
    {: pre}

    Do not use `oc rollout restart` for this step. It adds an annotation that the operator later removes, which restarts the pods a second time.
    {: important}

1. Delete and re-create the peer pods that were already running. A new policy applies only to pods that are created after the restart. Restarting the Cloud API Adaptor pods also breaks the connection to running peer pods, and commands such as `oc exec` fail with `ttrpc: closed`. Do this in a maintenance window.

1. Create a pod with an unsigned image and no annotation, as in [Step 4](#image-signing-test). It must end in `CreateContainerError`. A pod with a signed image must run.

A workload that is re-created later with an unsigned image, such as after a node drain or a scale-up, also fails.
{: note}

### Turning enforcement off
{: #image-signing-rollback}

Apply the original INITDATA that you saved in [Step 3](#image-signing-initdata), and restart the Cloud API Adaptor pods.

```sh
oc set data cm/peer-pods-cm -n openshift-sandboxed-containers-operator --from-file=INITDATA=initdata.orig.b64
oc delete pod -n openshift-sandboxed-containers-operator -l name=osc-caa-ds --wait=true
```
{: pre}

## Step 6: Prevent pods from overriding the policy
{: #image-signing-lock}

A user who can create pods can set the `io.katacontainers.config.hypervisor.cc_init_data` annotation with an INITDATA that has no image policy. The pod then runs unsigned images, even though the cluster policy is on. Block the annotation with a `ValidatingAdmissionPolicy`. This resource is built into {{site.data.keyword.redhat_openshift_notm}} 4.17 and later.

1. Save the following policy and binding as `deny-cc-init-data.yaml`.

    ```yaml
    apiVersion: admissionregistration.k8s.io/v1
    kind: ValidatingAdmissionPolicy
    metadata:
      name: deny-kata-cc-init-data
    spec:
      failurePolicy: Fail
      matchConstraints:
        resourceRules:
        - apiGroups: [""]
          apiVersions: ["v1"]
          operations: ["CREATE"]
          resources: ["pods"]
      validations:
      - expression: "!has(object.metadata.annotations) || !('io.katacontainers.config.hypervisor.cc_init_data' in object.metadata.annotations)"
        message: "cc_init_data may not be set on pods; the image signing policy is managed for the cluster"
    ---
    apiVersion: admissionregistration.k8s.io/v1
    kind: ValidatingAdmissionPolicyBinding
    metadata:
      name: deny-kata-cc-init-data
    spec:
      policyName: deny-kata-cc-init-data
      validationActions: [Deny]
      matchResources:
        namespaceSelector:
          matchExpressions:
          - key: kubernetes.io/metadata.name
            operator: NotIn
            values: [openshift-sandboxed-containers-operator, kube-system, openshift-kube-apiserver]
    ```
    {: codeblock}

    The `NotIn` list excludes platform namespaces. The policy does not cover pods in those namespaces, so do not run untrusted workloads there. The per-pod test in [Step 4](#image-signing-test) uses the annotation, so run it before you apply this policy.
    {: important}

1. Apply the policy.

    ```sh
    oc apply -f deny-cc-init-data.yaml
    ```
    {: pre}

Also restrict who can change the policy.
- Allow only trusted administrators to edit the `peer-pods-cm` ConfigMap in the `openshift-sandboxed-containers-operator` namespace. Anyone who can edit it can turn enforcement off or replace your public key.
- Restrict who can delete or change the `ValidatingAdmissionPolicy` and its binding.
- Protect the registry. Any image with a signature from your key is trusted, so keep the private key out of the cluster and sign only in CI.

## Using the OpenShift internal registry
{: #image-signing-internal-registry}

The pod VM cannot reach the in-cluster name of the OpenShift internal registry, `image-registry.openshift-image-registry.svc:5000`. It can use the public route of the registry. Use the route name for the image in the pod, in the policy, and in the `cosign sign` command. All three must match exactly.

1. Enable the default route, and get its host name. Use `<ROUTE>/<PROJECT>` as the `<REGISTRY_PATH>` in the other steps.

    ```sh
    oc patch configs.imageregistry.operator.openshift.io/cluster --type merge -p '{"spec":{"defaultRoute":true}}'
    oc get route default-route -n openshift-image-registry -o jsonpath='{.spec.host}'
    ```
    {: pre}

1. Build an example image in the cluster. Skip this step if you already have images to sign. Create the project, and save the following as `Dockerfile` in an empty directory.

    ```dockerfile
    FROM registry.access.redhat.com/ubi9/ubi-minimal:latest
    RUN echo "hello from myapp" > /etc/myapp-release
    CMD ["sleep", "infinity"]
    ```
    {: codeblock}

    From that directory, build the image. The build ends with `Push successful`. Then create a second tag of the same image, which you use as the unsigned image in [Step 4](#image-signing-test).

    ```sh
    oc new-project <PROJECT>
    oc new-build --name myapp --binary --strategy=docker -n <PROJECT>
    oc start-build myapp --from-dir=. --follow -n <PROJECT>
    oc tag myapp:latest myapp-unsigned:latest -n <PROJECT>
    ```
    {: pre}

    The `oc tag` command completes in the background. Run `oc get istag myapp-unsigned:latest -n <PROJECT>` until it lists the image before you continue. You can also build the image anywhere with `podman build` and push it to `<ROUTE>/<PROJECT>/myapp:latest` after the next steps.
    {: tip}

1. Create a service account that signs and pushes images, and one that the pods use to pull. Both need a token that does not expire, so create the tokens as secrets. The `oc create token` command returns tokens that expire after one hour. Save the following as `registry-accounts.yaml`, and replace `<PROJECT>` with your project name.

    ```yaml
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: registry-signer
      namespace: <PROJECT>
    ---
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: registry-puller
      namespace: <PROJECT>
    ---
    apiVersion: v1
    kind: Secret
    metadata:
      name: registry-signer-token
      namespace: <PROJECT>
      annotations:
        kubernetes.io/service-account.name: registry-signer
    type: kubernetes.io/service-account-token
    ---
    apiVersion: v1
    kind: Secret
    metadata:
      name: registry-puller-token
      namespace: <PROJECT>
      annotations:
        kubernetes.io/service-account.name: registry-puller
    type: kubernetes.io/service-account-token
    ```
    {: codeblock}

    ```sh
    oc apply -f registry-accounts.yaml
    oc policy add-role-to-user registry-editor -z registry-signer -n <PROJECT>
    oc policy add-role-to-user system:image-puller -z registry-puller -n <PROJECT>
    ```
    {: pre}

1. Create a pull secret for the route, and attach it to the `default` service account. The credentials that OpenShift creates automatically cover only the `.svc` names, which the VM cannot use.

    ```sh
    oc create secret docker-registry route-reg -n <PROJECT> --docker-server=<ROUTE> --docker-username=registry-puller \
      --docker-password="$(oc get secret registry-puller-token -n <PROJECT> -o jsonpath='{.data.token}' | base64 --decode)"
    oc patch sa default -n <PROJECT> -p '{"imagePullSecrets":[{"name":"route-reg"}]}'
    ```
    {: pre}

1. Log in to the registry with `cosign` as the signer.

    ```sh
    oc get secret registry-signer-token -n <PROJECT> -o jsonpath='{.data.token}' | base64 --decode | cosign login <ROUTE> -u registry-signer --password-stdin
    ```
    {: pre}

    The `podman login` and `skopeo login --password-stdin` commands can fail with `401 unable to retrieve auth token` when you use a token. Use `cosign login` instead.
    {: note}

1. Print the signer token, and copy it. Use it as `<SIGNER_TOKEN>` in the next command.

    ```sh
    oc get secret registry-signer-token -n <PROJECT> -o jsonpath='{.data.token}' | base64 --decode
    ```
    {: pre}

1. Get the digest of the image, and sign it with the route name in the image reference, as in [Step 2](#image-signing-sign). The registry can lag behind new tags and new service account rights by up to a minute, so retry a failed lookup.

    ```sh
    skopeo inspect --override-os linux --override-arch amd64 --creds registry-signer:<SIGNER_TOKEN> --format '{{.Digest}}' docker://<ROUTE>/<PROJECT>/myapp:latest
    cosign sign --yes --key cosign.key --new-bundle-format=false --use-signing-config=false <ROUTE>/<PROJECT>/myapp@<DIGEST>
    ```
    {: pre}

1. Verify the signature. The `myapp` repository must list a tag that ends in `.sig`. The `myapp-unsigned` repository must not.

    ```sh
    cosign verify --key cosign.pub <ROUTE>/<PROJECT>/myapp@<DIGEST>
    skopeo list-tags --creds registry-signer:<SIGNER_TOKEN> docker://<ROUTE>/<PROJECT>/myapp
    skopeo list-tags --creds registry-signer:<SIGNER_TOKEN> docker://<ROUTE>/<PROJECT>/myapp-unsigned
    ```
    {: pre}

1. Use these values in the other steps. Use `<ROUTE>/<PROJECT>` as the `<REGISTRY_PATH>` in the policy of [Step 3](#image-signing-initdata). In [Step 4](#image-signing-test), use `<ROUTE>/<PROJECT>/myapp:latest` as the signed image and `<ROUTE>/<PROJECT>/myapp-unsigned:latest` as the unsigned image. Run the test pods in `<PROJECT>`, because the pull secret is attached to the `default` service account of that project.

## Maintaining image signing
{: #image-signing-day2}

Adding an image
:   Sign the image as in [Step 2](#image-signing-sign). If a policy rule already covers its repository, nothing else is needed. Otherwise, add a rule in `initdata.toml`, and repeat [Step 3](#image-signing-initdata) from the encoding step and [Step 5](#image-signing-enable).

Rotating the signing key
:   1. Generate the new key.
    1. Sign every image with the new key in addition to the old signature. Both signatures can exist on the same image.
    1. In `initdata.toml`, replace the public key with the new public key, and apply the change as in [Step 5](#image-signing-enable).

    An image with both signatures runs under the new policy. An image with only the old signature is rejected as soon as the policy changes. Sign everything first, and switch the policy last. A rule takes one key.

Upgrading the operator or the peer pod image
:   The INITDATA in `peer-pods-cm` persists. After an upgrade, run the test in [Step 4](#image-signing-test) again to confirm that enforcement still works. Run it before the policy in [Step 6](#image-signing-lock) is applied, or remove the binding for the test.

Monitoring rejections
:   Rejected pulls appear as pod events.

    ```sh
    oc get events -A --field-selector reason=Failed | grep "Image policy rejected"
    ```
    {: pre}

## Troubleshooting image signing
{: #image-signing-ts}

The Kubernetes event on the pod contains the full error text. Start with `oc describe pod <pod>`.

| Symptom | Cause | Resolution |
|---|---|---|
| A signed image is rejected, and the error mentions `manifest unknown` for a tag that ends in `.sig`. | The image was signed with the default bundle layout of a newer `cosign`. | Sign again with `--new-bundle-format=false --use-signing-config=false` as in [Step 2](#image-signing-sign). The `skopeo list-tags` output must include a `.sig` tag. |
| The pod stays in `ContainerCreating` with the event `parsing initdata annotation failed`. | The `initdata.toml` file has a syntax error. Typically, the policy is inside `'''` quotes, or it spans more than one line. | Keep the `image_security_policy` value on one line inside single quotes, as in [Step 3](#image-signing-initdata). |
| An unsigned image runs although the policy is on. | The Cloud API Adaptor pods were not restarted, the pod existed before the change, the pod has a `cc_init_data` annotation, or a rule allows the image. | Check the pod annotations with `oc get pod <pod> -o jsonpath='{.metadata.annotations}'`. Check the policy with `oc get cm peer-pods-cm -n openshift-sandboxed-containers-operator -o jsonpath='{.data.INITDATA}' \| base64 --decode \| gunzip \| grep -A1 '^\[image\]'`. Apply [Step 6](#image-signing-lock). |
| A signed image is rejected, and there is no `.sig` error. | The policy has a different public key, or the signature is for a different digest than the digest that was pulled. | Run `cosign verify --key cosign.pub <REGISTRY_PATH>/<IMAGE>@<DIGEST>` for the digest of the pod, and compare the key in the policy with `cosign.pub`. |
| The pull fails with `401` or `UNAUTHORIZED`. | The VM has no credentials for the registry. | Attach a pull secret to the pod or service account. The image and its signature are in the same repository, so the same credentials apply. |
| The pull fails to connect or resolve the registry. | The registry is reachable only inside the cluster. | Use a registry that the VPC subnet of the pod VMs can reach, or the public route of the OpenShift internal registry. See [Using the OpenShift internal registry](#image-signing-internal-registry). |
| Every image is rejected after you set `default` to `reject`. | A repository that a workload needs has no rule. | Add a signed rule for it, or an explicit `insecureAcceptAnything` entry. |
{: caption="Image signing errors" caption-side="bottom"}

## Limitations
{: #image-signing-limits}

- Enforcement applies when a pod is created. It does not stop pods that are already running.
- The scope is pods that use the `kata-remote` runtime class.
- The image pull secrets of a pod that are passed to the VM are limited to 12,288 bytes in total.
- The OpenShift internal registry works only through its public route, with tokens that do not expire.
- A user who can edit `peer-pods-cm` or the admission policy, or who can push to the registry with your key, can defeat this control. See [Step 6](#image-signing-lock).
- The INITDATA is not covered by attestation on {{site.data.keyword.cloud_notm}} at this time. A trustee cannot verify that the VM received the policy that you intended. The protection of the policy relies on the access controls in [Step 6](#image-signing-lock).
