---

copyright:
  years: 2024, 2026

lastupdated: "2026-12-11"


keywords: change log, version history, IBM Object CSI Driver

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}




# IBM Object CSI Driver add-on version change log
{: #cl-add-ons-ibm-object-csi-driver}


Patch updates
:   Patch updates are delivered automatically by IBM and don't contain any feature updates or changes in the supported add-on and cluster versions.

Release updates
:   Release updates contain new features or changes in the supported add-on or cluster versions. You must manually apply release updates to your add-on.

To view a list of add-ons and the supported cluster versions, run the following command or see the [Supported cluster add-ons table](/docs/openshift?topic=openshift-supported-cluster-addon-versions).

```sh
ibmcloud oc cluster addon versions
```
{: pre}







## Supported versions
{: #cl-add-ons-ibm-object-csi-driver-supported-versions}

| Add-on version | Supported OpenShift versions |
|---|---|
| `1.0` | `>=4.18.0 <4.23.0` |
{: caption="Supported IBM Object CSI Driver add-on versions" caption-side="bottom"}




Review the version history for IBM Object CSI Driver.
{: shortdesc}


## Version 1.0
{: #cl-add-ons-ibm-object-csi-driver-1.0}


### 11 December 2026, Version 1.0 - v1.0.33_386626851
{: #cl-add-ons-ibm-object-csi-driver-v1033_386626851}

[Default version]{: tag-green}

- Resolves the following CVEs: [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/cve-2026-97054){: external}, [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/cve-2026-128085){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}, [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}, [CVE-2026-13595](https://nvd.nist.gov/vuln/detail/cve-2026-13595){: external}, [CVE-2026-53613](https://nvd.nist.gov/vuln/detail/cve-2026-53613){: external}, [CVE-2026-53615](https://nvd.nist.gov/vuln/detail/cve-2026-53615){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, [CVE-2026-41176](https://nvd.nist.gov/vuln/detail/cve-2026-41176){: external}, [CVE-2026-114437](https://nvd.nist.gov/vuln/detail/cve-2026-114437){: external}, [CVE-2026-78661](https://nvd.nist.gov/vuln/detail/cve-2026-78661){: external}, [CVE-2026-97045](https://nvd.nist.gov/vuln/detail/cve-2026-97045){: external}, and [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/cve-2026-111497){: external}.
- Updates Go to version `1.26.12`.
- Support for COS CSI driver deployment in RHCOS 10 worker nodes 
- Added bucket name and object path validation 
- Added validation for rclone config file content 
- Added validation for s3fs parameters to reject malformed or reserved options 
- s3fs updated to 1.97 
- rclone updated to 1.76.0 


### 09 November 2026, Version 1.0 - v1.0.32_384363918
{: #cl-add-ons-ibm-object-csi-driver-v1032_384363918}

- Updates Go to version `1.26.10`.
- Remove SCC related RBAC permissions from clusterroles in IKS clusters 
- rclone additional cli param support 
- s3fs updated to 1.95 


### 29 October 2026, Version 1.0 - v1.0.31_379588168
{: #cl-add-ons-ibm-object-csi-driver-v1031_379588168}

- Resolves the following CVEs: [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/cve-2026-111943){: external}, [CVE-2026-114406](https://nvd.nist.gov/vuln/detail/cve-2026-114406){: external}, [CVE-2026-114437](https://nvd.nist.gov/vuln/detail/cve-2026-114437){: external}, and [CVE-2026-41176](https://nvd.nist.gov/vuln/detail/cve-2026-41176){: external}.
- Updates Go to version `1.26.10`.
- Update rclone parameters classification logic to differentiate between config and cli params 
- Use restart instead of start on upgrade so cos-csi-mounter picks up the new binary 


### 15 October 2026, Version 1.0 - v1.0.30_379049185
{: #cl-add-ons-ibm-object-csi-driver-v1030_379049185}

- Resolves the following CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}, [CVE-2026-41176](https://nvd.nist.gov/vuln/detail/cve-2026-41176){: external}, [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/cve-2026-78667){: external}, [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-40467](https://nvd.nist.gov/vuln/detail/cve-2026-40467){: external}, [CVE-2026-40468](https://nvd.nist.gov/vuln/detail/cve-2026-40468){: external}, and [CVE-2026-40553](https://nvd.nist.gov/vuln/detail/cve-2026-40553){: external}.
- Updates Go to version `1.26.9`.
- Updated ControllerServer, NodeServer, and associated ClusterRoles to eliminate redundant cluster-info ConfigMap permissions. 
- Tightened RBAC permissions for the COS CSI Operator and removed cluster-info ConfigMap access. 
- Added robust validation checks for incoming request payloads across cos-csi-mounter APIs. 


### 25 September 2026, Version 1.0 - v1.0.29_373392591
{: #cl-add-ons-ibm-object-csi-driver-v1029_373392591}

- Resolves the following CVEs: [CVE-2026-14456](https://nvd.nist.gov/vuln/detail/cve-2026-14456){: external}, [CVE-2026-14457](https://nvd.nist.gov/vuln/detail/cve-2026-14457){: external}, [CVE-2026-18798](https://nvd.nist.gov/vuln/detail/cve-2026-18798){: external}, [CVE-2026-54874](https://nvd.nist.gov/vuln/detail/cve-2026-54874){: external}, [CVE-2026-56391](https://nvd.nist.gov/vuln/detail/cve-2026-56391){: external}, [CVE-2026-56392](https://nvd.nist.gov/vuln/detail/cve-2026-56392){: external}, [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/cve-2026-56854){: external}, [CVE-2026-56855](https://nvd.nist.gov/vuln/detail/cve-2026-56855){: external}, [CVE-2026-63072](https://nvd.nist.gov/vuln/detail/cve-2026-63072){: external}, [CVE-2026-63073](https://nvd.nist.gov/vuln/detail/cve-2026-63073){: external}, [CVE-2026-63074](https://nvd.nist.gov/vuln/detail/cve-2026-63074){: external}, [CVE-2026-63075](https://nvd.nist.gov/vuln/detail/cve-2026-63075){: external}, [CVE-2026-63076](https://nvd.nist.gov/vuln/detail/cve-2026-63076){: external}, [CVE-2026-78662](https://nvd.nist.gov/vuln/detail/cve-2026-78662){: external}, and [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}.
- Updates Go to version `1.26.8`.
- Remove shell from cos csi driver pods 


### 01 September 2026, Version 1.0 - v1.0.28_365471792
{: #cl-add-ons-ibm-object-csi-driver-v1028_365471792}

- Resolves the following CVEs: [CVE-2026-8286](https://nvd.nist.gov/vuln/detail/cve-2026-8286){: external}, [CVE-2026-9547](https://nvd.nist.gov/vuln/detail/cve-2026-9547){: external}, [CVE-2026-1965](https://nvd.nist.gov/vuln/detail/cve-2026-1965){: external}, [CVE-2026-3783](https://nvd.nist.gov/vuln/detail/cve-2026-3783){: external}, [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, and [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}.
- Updates Go to version `1.26.6`.
- Fix cos-csi-mounter RPM package upgrade issue on RHCOS nodes 


### 20 August 2026, Version 1.0 - v1.0.27_360474192
{: #cl-add-ons-ibm-object-csi-driver-v1027_360474192}

- Resolves the following CVEs: [CVE-2026-41176](https://nvd.nist.gov/vuln/detail/cve-2026-41176){: external}, [GO-2026-6061](https://pkg.go.dev/vuln/go-2026-6061){: external}, [CVE-2026-71309](https://nvd.nist.gov/vuln/detail/cve-2026-71309){: external}, [CVE-2026-71312](https://nvd.nist.gov/vuln/detail/cve-2026-71312){: external}, [CVE-2026-71310](https://nvd.nist.gov/vuln/detail/cve-2026-71310){: external}, [CVE-2026-71311](https://nvd.nist.gov/vuln/detail/cve-2026-71311){: external}, [CVE-2026-71313](https://nvd.nist.gov/vuln/detail/cve-2026-71313){: external}, [GHSA-3x6r-wxxg-53vv](https://github.com/advisories/ghsa-3x6r-wxxg-53vv){: external}, [GHSA-8mxv-9xhp-86h4](https://github.com/advisories/ghsa-8mxv-9xhp-86h4){: external}, [GHSA-h4mf-4v27-hggj](https://github.com/advisories/ghsa-h4mf-4v27-hggj){: external}, and [GHSA-gwfq-86j8-7qhv](https://github.com/advisories/ghsa-gwfq-86j8-7qhv){: external}.
- Updates Go to version `1.26.5`.
- Updates rclone mounter version to 1.75.0 


### 10 August 2026, Version 1.0 - v1.0.26_360474192
{: #cl-add-ons-ibm-object-csi-driver-v1026_360474192}

- Updates Go to version `1.26.5`.
- Added max_background=1000 as a new mount option in S3FS storage classes. 
- Removed the sigv2 S3FS option in favor of the default sigv4 signature version. 
- Added the instance_name option to S3FS mount configurations. 


### 28 July 2026, Version 1.0 - v1.0.25_357184891
{: #cl-add-ons-ibm-object-csi-driver-v1025_357184891}

- Resolves the following CVEs: [CVE-2026-41178](https://nvd.nist.gov/vuln/detail/cve-2026-41178){: external}, [CVE-2026-54369](https://nvd.nist.gov/vuln/detail/cve-2026-54369){: external}, [CVE-2026-54370](https://nvd.nist.gov/vuln/detail/cve-2026-54370){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}, [CVE-2026-33813](https://nvd.nist.gov/vuln/detail/cve-2026-33813){: external}, [CVE-2026-46601](https://nvd.nist.gov/vuln/detail/cve-2026-46601){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [GHSA-3fxj-6jh8-hvhx](https://github.com/advisories/ghsa-3fxj-6jh8-hvhx){: external}, [GHSA-9g5q-2w5x-hmxf](https://github.com/advisories/ghsa-9g5q-2w5x-hmxf){: external}, [GHSA-rjr7-jggh-pgcp](https://github.com/advisories/ghsa-rjr7-jggh-pgcp){: external}, and [GHSA-hrxh-6v49-42gf](https://github.com/advisories/ghsa-hrxh-6v49-42gf){: external}.
- Updates Go to version `1.26.5`.
- Updates rclone mounter version to 1.74.4 
- Skip cipher_suites=default when passed as mountOptions in CSI secret 


### 16 July 2026, Version 1.0 - v1.0.24_354254613
{: #cl-add-ons-ibm-object-csi-driver-v1024_354254613}

- Resolves the following CVEs: [CVE-2026-33813](https://nvd.nist.gov/vuln/detail/cve-2026-33813){: external}, [CVE-2026-46601](https://nvd.nist.gov/vuln/detail/cve-2026-46601){: external}, and [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}.
- Updates Go to version `1.26.4`.
- Added support for additional bucket mounts in read-only mode


### 03 July 2026, Version 1.0 - v1.0.23_349336907
{: #cl-add-ons-ibm-object-csi-driver-v1023_349336907}

- Resolves the following CVEs: [CVE-2026-2303](https://nvd.nist.gov/vuln/detail/cve-2026-2303){: external}.
- Updates Go to version `1.26.4`.
- Added support for Cross-Regional StorageClass


### 22 June 2026, Version 1.0 - v1.0.22_348679631
{: #cl-add-ons-ibm-object-csi-driver-v1022_348679631}

- Resolves the following CVEs: [CVE-2026-34182](https://nvd.nist.gov/vuln/detail/cve-2026-34182){: external}, [CVE-2026-34183](https://nvd.nist.gov/vuln/detail/cve-2026-34183){: external}, [CVE-2026-45445](https://nvd.nist.gov/vuln/detail/cve-2026-45445){: external}, [CVE-2026-45447](https://nvd.nist.gov/vuln/detail/cve-2026-45447){: external}, [CVE-2026-34180](https://nvd.nist.gov/vuln/detail/cve-2026-34180){: external}, [CVE-2026-34181](https://nvd.nist.gov/vuln/detail/cve-2026-34181){: external}, [CVE-2026-42764](https://nvd.nist.gov/vuln/detail/cve-2026-42764){: external}, [CVE-2026-42766](https://nvd.nist.gov/vuln/detail/cve-2026-42766){: external}, [CVE-2026-42767](https://nvd.nist.gov/vuln/detail/cve-2026-42767){: external}, [CVE-2026-42768](https://nvd.nist.gov/vuln/detail/cve-2026-42768){: external}, [CVE-2026-42769](https://nvd.nist.gov/vuln/detail/cve-2026-42769){: external}, [CVE-2026-42770](https://nvd.nist.gov/vuln/detail/cve-2026-42770){: external}, [CVE-2026-7383](https://nvd.nist.gov/vuln/detail/cve-2026-7383){: external}, [CVE-2026-9076](https://nvd.nist.gov/vuln/detail/cve-2026-9076){: external}, [CVE-2026-45446](https://nvd.nist.gov/vuln/detail/cve-2026-45446){: external}, [CVE-2026-49980](https://nvd.nist.gov/vuln/detail/cve-2026-49980){: external}, and [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}.
- Updates Go to version `1.26.4`.
- Updates rclone mounter version to 1.74.3 


### 09 June 2026, Version 1.0 - v1.0.21_333133599
{: #cl-add-ons-ibm-object-csi-driver-v1021_333133599}

- Resolves the following CVEs: [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}, [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/cve-2026-39836){: external}, [CVE-2026-31790](https://nvd.nist.gov/vuln/detail/cve-2026-31790){: external}, [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-28390](https://nvd.nist.gov/vuln/detail/cve-2026-28390){: external}, [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/cve-2026-33811){: external}, [CVE-2026-39820](https://nvd.nist.gov/vuln/detail/cve-2026-39820){: external}, [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/cve-2026-42499){: external}, [CVE-2026-44973](https://nvd.nist.gov/vuln/detail/cve-2026-44973){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}, [CVE-2026-40355](https://nvd.nist.gov/vuln/detail/cve-2026-40355){: external}, [CVE-2026-40356](https://nvd.nist.gov/vuln/detail/cve-2026-40356){: external}, [CVE-2026-4878](https://nvd.nist.gov/vuln/detail/cve-2026-4878){: external}, [CVE-2026-29111](https://nvd.nist.gov/vuln/detail/cve-2026-29111){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}, [CVE-2026-39825](https://nvd.nist.gov/vuln/detail/cve-2026-39825){: external}, and [CVE-2026-44740](https://nvd.nist.gov/vuln/detail/cve-2026-44740){: external}.
- Updates Go to version `1.26.4`.
- Updates rclone mounter version to 1.74.2 


### 25 May 2026, Version 1.0 - v1.0.20_333133599
{: #cl-add-ons-ibm-object-csi-driver-v1020_333133599}

- Resolves the following CVEs: [CVE-2026-4878](https://nvd.nist.gov/vuln/detail/cve-2026-4878){: external}, [CVE-2026-29111](https://nvd.nist.gov/vuln/detail/cve-2026-29111){: external}, [CVE-2026-32952](https://nvd.nist.gov/vuln/detail/cve-2026-32952){: external}, and [CVE-2026-29181](https://nvd.nist.gov/vuln/detail/cve-2026-29181){: external}.
- Updates Go to version `1.25.9`.
- Updates rclone mounter version to 1.74.1 


### 26 April 2026, Version 1.0 - v1.0.19_333133599
{: #cl-add-ons-ibm-object-csi-driver-v1019_333133599}

- Resolves the following CVEs: [CVE-2026-27135](https://nvd.nist.gov/vuln/detail/cve-2026-27135){: external}, [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/cve-2026-32280){: external}, [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/cve-2026-32283){: external}, [CVE-2026-32289](https://nvd.nist.gov/vuln/detail/cve-2026-32289){: external}, [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/cve-2026-32281){: external}, [CVE-2026-32288](https://nvd.nist.gov/vuln/detail/cve-2026-32288){: external}, [CVE-2026-33809](https://nvd.nist.gov/vuln/detail/cve-2026-33809){: external}, [CVE-2026-41176](https://nvd.nist.gov/vuln/detail/cve-2026-41176){: external}, and [CVE-2026-41179](https://nvd.nist.gov/vuln/detail/cve-2026-41179){: external}.
- Updates Go to version `1.25.9`.
- Updates rclone mounter version to 1.73.5. Fixes GHSA-xmrv-pmrh-hhx2 


### 02 April 2026, Version 1.0 - v1.0.18_320539369
{: #cl-add-ons-ibm-object-csi-driver-v1018_320539369}

- Resolves the following CVEs: [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/cve-2026-33186){: external}.
- Updates Go to version `1.25.8`.
- Updates rclone mounter version to 1.73.3 


### 24 March 2026, Version 1.0 - v1.0.17_320539369
{: #cl-add-ons-ibm-object-csi-driver-v1017_320539369}

- Resolves the following CVEs: [CVE-2026-27142](https://nvd.nist.gov/vuln/detail/cve-2026-27142){: external}, [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/cve-2026-27139){: external}, [CVE-2026-1229](https://nvd.nist.gov/vuln/detail/cve-2026-1229){: external}, and [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/cve-2026-25679){: external}.
- Updates Go to version `1.25.8`.
- Updates rclone mounter version to 1.73.2 
- Adds support for setting the quota limit for the buckets.


### 14 November 2025, Version 1.0 - v1.0.13_297764008
{: #cl-add-ons-ibm-object-csi-driver-v1013_297764008}

- Resolves the following CVEs: [CVE-2025-58185](https://nvd.nist.gov/vuln/detail/cve-2025-58185){: external}, [CVE-2025-58189](https://nvd.nist.gov/vuln/detail/cve-2025-58189){: external}, [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/cve-2025-61723){: external}, [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/cve-2025-61725){: external}, and [CVE-2025-5318](https://nvd.nist.gov/vuln/detail/cve-2025-5318){: external}.
- Updates Go to version `1.25.4`.
- Update mountOptions for existing S3FS and `rclone` storage classes for improved performance. 
