---

copyright:
  years: 2024, 2026

lastupdated: "2026-12-11"


keywords: change log, version history, OpenShift Virtualization

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}




# OpenShift Virtualization add-on version change log
{: #cl-add-ons-openshift-virtualization}


Patch updates
:   Patch updates are delivered automatically by IBM and don't contain any feature updates or changes in the supported add-on and cluster versions.

Release updates
:   Release updates contain new features or changes in the supported add-on or cluster versions. You must manually apply release updates to your add-on.

To view a list of add-ons and the supported cluster versions, run the following command or see the [Supported cluster add-ons table](/docs/openshift?topic=openshift-supported-cluster-addon-versions).

```sh
ibmcloud oc cluster addon versions
```
{: pre}


Review the version history for OpenShift Virtualization.
{: shortdesc}


## Version 4.22
{: #cl-add-ons-openshift-virtualization-4.22}


### 11 December 2026, Version 4.22 - v1.0.13_4.22_389054699
{: #cl-add-ons-openshift-virtualization-v1013_422_389054699}

[Default version]{: tag-green}

- Updates Go to version `1.27.4`.
- kubevirt-hyperconverged-operator.v4.22.18
- kubernetes-nmstate-operator.4.22.0-202611240145
- node-maintenance-operator.v5.7.1
- clusterkubedescheduleroperator.v5.4.4
- Resolves the following Prisma CVEs: [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}, and [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}.


### 27 October 2026, Version 4.22 - v1.0.12_4.22_381687865
{: #cl-add-ons-openshift-virtualization-v1012_422_381687865}

- Updates Go to version `1.26.10`.
- kubevirt-hyperconverged-operator.v4.22.12
- kubernetes-nmstate-operator.4.22.0-202610141231
- node-maintenance-operator.v5.7.1
- Resolves the following Prisma CVEs: [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}, and [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/cve-2026-81870){: external}.


### 22 October 2026, Version 4.22 - v1.0.12_4.22_380378239
{: #cl-add-ons-openshift-virtualization-v1012_422_380378239}

[Default version]{: tag-green}

- Updates Go to version `1.26.9`.
- kubevirt-hyperconverged-operator.v4.22.12
- kubernetes-nmstate-operator.4.21.0-202609301304
- node-maintenance-operator.v5.7.1
- Resolves the following Prisma CVEs: [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}, and [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/cve-2026-81870){: external}.


### 14 September 2026, Version 4.22 - v1.0.10_4.22_368659156
{: #cl-add-ons-openshift-virtualization-v1010_422_368659156}

- Updates Go to version `1.26.8`.
- kubevirt-hyperconverged-operator.v4.22.6
- kubernetes-nmstate-operator.4.22.0-202608260901
- node-maintenance-operator.v5.7.1


## Version 4.21
{: #cl-add-ons-openshift-virtualization-4.21}


### 11 December 2026, Version 4.21 - v1.0.13_4.21_389054699
{: #cl-add-ons-openshift-virtualization-v1013_421_389054699}

[Default version]{: tag-green}

- Updates Go to version `1.27.4`.
- kubevirt-hyperconverged-operator.v4.21.29
- kubernetes-nmstate-operator.4.21.0-202611240303
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}, and [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}.


### 27 October 2026, Version 4.21 - v1.0.12_4.21_381687865
{: #cl-add-ons-openshift-virtualization-v1012_421_381687865}

- Updates Go to version `1.26.10`.
- kubevirt-hyperconverged-operator.v4.21.17
- kubernetes-nmstate-operator.4.21.0-202610150841
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}, and [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/cve-2026-81870){: external}.


### 22 October 2026, Version 4.21 - v1.0.12_4.21_380378239
{: #cl-add-ons-openshift-virtualization-v1012_421_380378239}

[Default version]{: tag-green}

- Updates Go to version `1.26.9`.
- kubevirt-hyperconverged-operator.v4.21.17
- kubernetes-nmstate-operator.4.21.0-202610070332
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}, and [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/cve-2026-81870){: external}.


### 28 September 2026, Version 4.21 - v1.0.11_4.21_373756836
{: #cl-add-ons-openshift-virtualization-v1011_421_373756836}

- Updates Go to version `1.26.8`.
- kubevirt-hyperconverged-operator.v4.21.17
- kubernetes-nmstate-operator.4.21.0-202609090243
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}, and [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}.


### 14 September 2026, Version 4.21 - v1.0.10_4.21_368659156
{: #cl-add-ons-openshift-virtualization-v1010_421_368659156}

- Updates Go to version `1.26.8`.
- kubevirt-hyperconverged-operator.v4.21.17
- kubernetes-nmstate-operator.4.21.0-202608241535
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}.


### 31 August 2026, Version 4.21 - v1.0.9_4.21_366720299
{: #cl-add-ons-openshift-virtualization-v109_421_366720299}

- Updates Go to version `1.26.6`.
- kubevirt-hyperconverged-operator.v4.21.16
- kubernetes-nmstate-operator.4.21.0-202608172306
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, and [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}.


### 10 August 2026, Version 4.21 - v1.0.8_4.21
{: #cl-add-ons-openshift-virtualization-v108_421}

- Updates Go to version `1.26.5`.
- Update cpu and memory requests/limits for ibm-openshift-virt-operator pods 
- kubevirt-hyperconverged-operator.v4.21.13
- kubernetes-nmstate-operator.4.21.0-202607221131
- node-maintenance-operator.v5.6.1


### 06 August 2026, Version 4.21 - v1.0.7_4.21_360518333
{: #cl-add-ons-openshift-virtualization-v107_421_360518333}

- Updates Go to version `1.26.5`.
- Populate RedHat operators version in IBMOpenShiftVirtualization CR 
- kubevirt-hyperconverged-operator.v4.21.13
- kubernetes-nmstate-operator.4.21.0-202607221131
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-25934](https://nvd.nist.gov/vuln/detail/cve-2026-25934){: external}, [CVE-2026-34165](https://nvd.nist.gov/vuln/detail/cve-2026-34165){: external}, [CVE-2026-44973](https://nvd.nist.gov/vuln/detail/cve-2026-44973){: external}, [CVE-2026-41506](https://nvd.nist.gov/vuln/detail/cve-2026-41506){: external}, [CVE-2026-45022](https://nvd.nist.gov/vuln/detail/cve-2026-45022){: external}, [CVE-2026-44740](https://nvd.nist.gov/vuln/detail/cve-2026-44740){: external}, [CVE-2026-45571](https://nvd.nist.gov/vuln/detail/cve-2026-45571){: external}, [CVE-2026-33762](https://nvd.nist.gov/vuln/detail/cve-2026-33762){: external}, [CVE-2026-53488](https://nvd.nist.gov/vuln/detail/cve-2026-53488){: external}, [CVE-2026-50163](https://nvd.nist.gov/vuln/detail/cve-2026-50163){: external}, [CVE-2026-45570](https://nvd.nist.gov/vuln/detail/cve-2026-45570){: external}, [CVE-2026-49478](https://nvd.nist.gov/vuln/detail/cve-2026-49478){: external}, [CVE-2026-39822](https://nvd.nist.gov/vuln/detail/cve-2026-39822){: external}, [CVE-2026-41178](https://nvd.nist.gov/vuln/detail/cve-2026-41178){: external}, [CVE-2026-47262](https://nvd.nist.gov/vuln/detail/cve-2026-47262){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [GHSA-gcjh-h69q-9w9g](https://github.com/advisories/ghsa-gcjh-h69q-9w9g){: external}, [GHSA-hrxh-6v49-42gf](https://github.com/advisories/ghsa-hrxh-6v49-42gf){: external}, and [GHSA-w5pp-99ch-qj29](https://github.com/advisories/ghsa-w5pp-99ch-qj29){: external}.


### 25 June 2026, Version 4.21 - v1.0.5_4.21_351283493
{: #cl-add-ons-openshift-virtualization-v105_421_351283493}

- Updates Go to version `1.26.4`.
- kubevirt-hyperconverged-operator.v4.21.10
- kubernetes-nmstate-operator.4.21.0-202606171653
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-41178](https://nvd.nist.gov/vuln/detail/cve-2026-41178){: external}, [CVE-2026-47262](https://nvd.nist.gov/vuln/detail/cve-2026-47262){: external}, and [CVE-2026-53488](https://nvd.nist.gov/vuln/detail/cve-2026-53488){: external}.


### 15 June 2026, Version 4.21 - v1.0.4_4.21_347026591
{: #cl-add-ons-openshift-virtualization-v104_421_347026591}

- Resolves the following CVEs: [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, and [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}.
- Updates Go to version `1.26.4`.
- kubevirt-hyperconverged-operator.v4.21.8
- kubernetes-nmstate-operator.4.21.0-202605270323
- node-maintenance-operator.v5.6.1
- Resolves the following Prisma CVEs: [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/cve-2026-33811){: external}, [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}, [CVE-2026-39820](https://nvd.nist.gov/vuln/detail/cve-2026-39820){: external}, [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/cve-2026-39836){: external}, [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/cve-2026-42499){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, and [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}.


## Version 4.20
{: #cl-add-ons-openshift-virtualization-4.20}


### 15 June 2026, Version 4.20 - v1.0.4_4.20_347026591
{: #cl-add-ons-openshift-virtualization-v104_420_347026591}

- Resolves the following CVEs: [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, and [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}.
- Updates Go to version `1.26.4`.
- kubevirt-hyperconverged-operator.v4.20.15
- kubernetes-nmstate-operator.4.20.0-202605130318
- node-maintenance-operator.v5.5.0
- Resolves the following Prisma CVEs: [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/cve-2026-33811){: external}, [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}, [CVE-2026-39820](https://nvd.nist.gov/vuln/detail/cve-2026-39820){: external}, [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/cve-2026-39836){: external}, [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/cve-2026-42499){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, and [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}.
