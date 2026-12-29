---

copyright:
  years: 2024, 2026

lastupdated: "2026-12-29"


keywords: change log, version history, OpenShift AI

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}




# OpenShift AI add-on version change log
{: #cl-add-ons-openshift-ai}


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
{: #cl-add-ons-openshift-ai-supported-versions}

| Add-on version | Supported OpenShift versions |
|---|---|
| `421` | `>=4.21.0 <4.23.0` |
| `420` | `>=4.20.0 <4.22.0` |
| `419` | `>=4.19.0 <4.22.0` |
| `418` | `>=4.18.0 <4.20.0` |
| `417` | `>=4.17.0 <4.19.0` |
{: caption="Supported OpenShift AI add-on versions" caption-side="bottom"}


Review the version history for OpenShift AI.
{: shortdesc}


## Version 421
{: #cl-add-ons-openshift-ai-421}


### 15 December 2026, Version 421 - 421.0.0_TBD
{: #cl-add-ons-openshift-ai-42100_TBD}

- Updates Go to version `1.27.4`.
- Installs Red Hat `openshift-ai` operator version `3.5.4`.
- Optionally installs NFD operator based on latest version available for channel `stable`.
- Optionally installs NVIDIA GPU operator based on latest version available for channel `stable`.
- Optionally installs Pipeline operator based on latest version available for channel `latest`.


## Version 420
{: #cl-add-ons-openshift-ai-420}


### 14 December 2026, Version 420 - 420.0.7_389339316
{: #cl-add-ons-openshift-ai-42007_389339316}

[Default version]{: tag-green}

- Resolves the following CVEs: [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}, [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/cve-2026-97054){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}, [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, and [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}.
- Updates Go to version `1.27.4`.


### 10 November 2026, Version 420 - 420.0.5_383998933
{: #cl-add-ons-openshift-ai-42005_383998933}

- Resolves the following CVEs: [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/cve-2026-78659){: external}, [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/cve-2026-94440){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/cve-2026-111943){: external}, [CVE-2026-114406](https://nvd.nist.gov/vuln/detail/cve-2026-114406){: external}, [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/cve-2026-97030){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 28 October 2026, Version 420 - 420.0.5_380560911
{: #cl-add-ons-openshift-ai-42005_380560911}

- Resolves the following CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 17 September 2026, Version 420 - 420.0.4_3370991846
{: #cl-add-ons-openshift-ai-42004_3370991846}

- Resolves the following CVEs: [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}, [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}, and [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/cve-2026-84303){: external}.
- Updates Go to version `1.26.6`.


### 10 August 2026, Version 420 - v420.0.3_361259361
{: #cl-add-ons-openshift-ai-v42003_361259361}

- Resolves the following CVEs: [GHSA-gcjh-h69q-9w9g](https://github.com/advisories/ghsa-gcjh-h69q-9w9g){: external}.
- Updates Go to version `1.26.5`.


### 04 August 2026, Version 420 - v420.0.2_360056330
{: #cl-add-ons-openshift-ai-v42002_360056330}

- Resolves the following CVEs: [GO-2026-6061](https://pkg.go.dev/vuln/go-2026-6061){: external}, [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, and [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}.
- Updates Go to version `1.26.5`.


### 08 July 2026, Version 420 - 420.0.0_349689605
{: #cl-add-ons-openshift-ai-42000_349689605}

- Updates Go to version `1.25.11`.
- Installs Red Hat `openshift-ai` operator version `3.4.2`.
- Optionally installs NFD operator based on latest version available for channel `stable`.
- Optionally installs NVIDIA GPU operator based on latest version available for channel `stable`.
- Optionally installs Pipeline operator based on latest version available for channel `latest`.


## Version 419
{: #cl-add-ons-openshift-ai-419}


### 14 December 2026, Version 419 - 419.1.6_389339285
{: #cl-add-ons-openshift-ai-41916_389339285}

[Default version]{: tag-green}

- Resolves the following CVEs: [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}, [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/cve-2026-97054){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}, [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, and [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}.
- Updates Go to version `1.27.4`.


### 10 November 2026, Version 419 - 419.1.5_383999138
{: #cl-add-ons-openshift-ai-41915_383999138}

- Resolves the following CVEs: [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/cve-2026-78659){: external}, [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/cve-2026-94440){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/cve-2026-111943){: external}, [CVE-2026-114406](https://nvd.nist.gov/vuln/detail/cve-2026-114406){: external}, [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/cve-2026-97030){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 28 October 2026, Version 419 - 419.1.4_380560732
{: #cl-add-ons-openshift-ai-41914_380560732}

- Resolves the following CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 17 September 2026, Version 419 - 419.1.3_370991899
{: #cl-add-ons-openshift-ai-41913_370991899}

- Resolves the following CVEs: [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}, [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}, and [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/cve-2026-84303){: external}.
- Updates Go to version `1.26.6`.


### 10 August 2026, Version 419 - v419.1.2_361259372
{: #cl-add-ons-openshift-ai-v41912_361259372}

- Resolves the following CVEs: [GHSA-gcjh-h69q-9w9g](https://github.com/advisories/ghsa-gcjh-h69q-9w9g){: external}.
- Updates Go to version `1.26.5`.


### 03 August 2026, Version 419 - v419.1.1_359492648
{: #cl-add-ons-openshift-ai-v41911_359492648}

- Resolves the following CVEs: [GO-2026-6061](https://pkg.go.dev/vuln/go-2026-6061){: external}, [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, and [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}.
- Updates Go to version `1.26.5`.


### 23 June 2026, Version 419 - v419.1.0_348058306
{: #cl-add-ons-openshift-ai-v41910_348058306}

- Updates Go to version `1.25.11`.
- Installs Red Hat `openshift-ai` operator version `3.4.0`.


### 25 May 2026, Version 419 - v419.0.2_340316372
{: #cl-add-ons-openshift-ai-v41902_340316372}

- Resolves the following CVEs: [CVE-2026-40938](https://nvd.nist.gov/vuln/detail/cve-2026-40938){: external}, [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/cve-2026-39883){: external}, [CVE-2026-40923](https://nvd.nist.gov/vuln/detail/cve-2026-40923){: external}, [CVE-2026-40924](https://nvd.nist.gov/vuln/detail/cve-2026-40924){: external}, [CVE-2026-39882](https://nvd.nist.gov/vuln/detail/cve-2026-39882){: external}, and [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}.
- Updates Go to version `1.25.10`.
- Installs Red Hat `openshift-ai` operator version `3.3.2`.


### 26 April 2026, Version 419 - v419.0.0_333601315
{: #cl-add-ons-openshift-ai-v41900_333601315}

- Resolves the following CVEs: [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/cve-2026-25679){: external}, [CVE-2026-33211](https://nvd.nist.gov/vuln/detail/cve-2026-33211){: external}, [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/cve-2026-33186){: external}, and [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/cve-2026-27139){: external}.
- Updates Go to version `1.25.9`.
- Installs Red Hat `openshift-ai` operator version `3.3.0`.
- Optionally installs NFD operator based on latest version available for channel `stable`.
- Optionally installs NVIDIA GPU operator based on latest version available for channel `stable`.
- Optionally installs Pipeline operator based on latest version available for channel `latest`.


### 09 June 2025, Version 419 - v419.0.3_346505061
{: #cl-add-ons-openshift-ai-v41903_346505061}

- Resolves the following CVEs: [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}, and [CVE-2026-39882](https://nvd.nist.gov/vuln/detail/cve-2026-39882){: external}.
- Updates Go to version `1.25.10`.


## Version 418
{: #cl-add-ons-openshift-ai-418}


### 28 December 2026, Version 418 - 418.1.9_392676763
{: #cl-add-ons-openshift-ai-41819_392676763}

[Default version]{: tag-green}

- Resolves the following CVEs: [CVE-2026-150494](https://nvd.nist.gov/vuln/detail/cve-2026-150494){: external}, [CVE-2026-146838](https://nvd.nist.gov/vuln/detail/cve-2026-146838){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, and [CVE-2026-97044](https://nvd.nist.gov/vuln/detail/cve-2026-97044){: external}.
- Updates Go to version `1.27.4`.
- This build fixes the OLMv0 role aggregation privilege escalation critical vulnerability. 


### 14 December 2026, Version 418 - 418.1.8_389339069
{: #cl-add-ons-openshift-ai-41818_389339069}

- Resolves the following CVEs: [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}, [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/cve-2026-97054){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}, [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, and [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}.
- Updates Go to version `1.27.4`.


### 10 November 2026, Version 418 - 418.1.7_383999661
{: #cl-add-ons-openshift-ai-41817_383999661}

- Resolves the following CVEs: [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/cve-2026-78659){: external}, [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/cve-2026-94440){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/cve-2026-111943){: external}, [CVE-2026-114406](https://nvd.nist.gov/vuln/detail/cve-2026-114406){: external}, [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/cve-2026-97030){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 28 October 2026, Version 418 - 418.1.6_380560874
{: #cl-add-ons-openshift-ai-41816_380560874}

- Resolves the following CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 17 September 2026, Version 418 - 418.1.5_370992078
{: #cl-add-ons-openshift-ai-41815_370992078}

- Resolves the following CVEs: [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}, [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}, and [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/cve-2026-84303){: external}.
- Updates Go to version `1.26.6`.


### 10 August 2026, Version 418 - v418.1.4_361259339
{: #cl-add-ons-openshift-ai-v41814_361259339}

- Resolves the following CVEs: [GHSA-gcjh-h69q-9w9g](https://github.com/advisories/ghsa-gcjh-h69q-9w9g){: external}.
- Updates Go to version `1.26.5`.


### 03 August 2026, Version 418 - 418.1.3_359492573
{: #cl-add-ons-openshift-ai-41813_359492573}

- Resolves the following CVEs: [GO-2026-6061](https://pkg.go.dev/vuln/go-2026-6061){: external}, [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}, [CVE-2026-42504](https://nvd.nist.gov/vuln/detail/cve-2026-42504){: external}, [CVE-2026-42507](https://nvd.nist.gov/vuln/detail/cve-2026-42507){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}, and [CVE-2026-27145](https://nvd.nist.gov/vuln/detail/cve-2026-27145){: external}.
- Updates Go to version `1.26.4`.


### 09 June 2026, Version 418 - 418.1.2_346505318
{: #cl-add-ons-openshift-ai-41812_346505318}

- Resolves the following CVEs: [CVE-2026-39882](https://nvd.nist.gov/vuln/detail/cve-2026-39882){: external}, [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}, [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/cve-2026-33811){: external}, [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}, [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/cve-2026-39836){: external}, [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}, and [CVE-2026-39882](https://nvd.nist.gov/vuln/detail/cve-2026-39882){: external}.
- Updates Go to version `1.25.10`.


### 18 May 2026, Version 418 - v418.1.1_339109080
{: #cl-add-ons-openshift-ai-v41811_339109080}

- Resolves the following CVEs: [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/cve-2026-25679){: external}, [CVE-2026-33211](https://nvd.nist.gov/vuln/detail/cve-2026-33211){: external}, [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/cve-2026-33186){: external}, [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/cve-2026-27139){: external}, [CVE-2026-27142](https://nvd.nist.gov/vuln/detail/cve-2026-27142){: external}, [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/cve-2026-32281){: external}, [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/cve-2026-32280){: external}, [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/cve-2026-32283){: external}, [CVE-2026-40161](https://nvd.nist.gov/vuln/detail/cve-2026-40161){: external}, [CVE-2026-40938](https://nvd.nist.gov/vuln/detail/cve-2026-40938){: external}, [CVE-2026-32289](https://nvd.nist.gov/vuln/detail/cve-2026-32289){: external}, [CVE-2026-25542](https://nvd.nist.gov/vuln/detail/cve-2026-25542){: external}, [CVE-2026-40923](https://nvd.nist.gov/vuln/detail/cve-2026-40923){: external}, and [CVE-2026-40924](https://nvd.nist.gov/vuln/detail/cve-2026-40924){: external}.
- Updates Go to version `1.25.9`.
- Installs Red Hat `openshift-ai` operator version `2.25.6`.


### 03 March 2026, Version 418 - v418.1.0_320919095
{: #cl-add-ons-openshift-ai-v41810_320919095}

- Resolves the following CVEs: [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/cve-2025-61727){: external}, [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/cve-2025-61729){: external}, [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/cve-2025-61726){: external}, [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/cve-2025-61730){: external}, [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/cve-2025-68121){: external}, [CVE-2026-0861](https://nvd.nist.gov/vuln/detail/cve-2026-0861){: external}, [CVE-2025-15281](https://nvd.nist.gov/vuln/detail/cve-2025-15281){: external}, and [CVE-2026-0915](https://nvd.nist.gov/vuln/detail/cve-2026-0915){: external}.
- Updates Go to version `1.25.7`.
- Installs Red Hat `openshift-ai` operator version `2.25.2`.


### 11 November 2025, Version 418 - v418.0.0_295927267
{: #cl-add-ons-openshift-ai-v41800_295927267}

- Resolves the following CVEs: [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, and [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}.
- Updates Go to version `1.25.3`.
- Installs Red Hat `openshift-ai` operator version `2.22.2`.
- Optionally installs NFD operator based on latest version available for channel `stable`.
- Optionally installs NVIDIA GPU operator based on latest version available for channel `stable`.
- Optionally installs Pipeline operator based on latest version available for channel `latest`.


## Version 417
{: #cl-add-ons-openshift-ai-417}


### 28 December 2026, Version 417 - 417.1.9_392676778
{: #cl-add-ons-openshift-ai-41719_392676778}

[Default version]{: tag-green}

- Resolves the following CVEs: [CVE-2026-150494](https://nvd.nist.gov/vuln/detail/cve-2026-150494){: external}, [CVE-2026-146838](https://nvd.nist.gov/vuln/detail/cve-2026-146838){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, and [CVE-2026-97044](https://nvd.nist.gov/vuln/detail/cve-2026-97044){: external}.
- Updates Go to version `1.27.4`.
- This build fixes the OLMv0 role aggregation privilege escalation critical vulnerability. 


### 14 December 2026, Version 417 - 417.1.8_389289933
{: #cl-add-ons-openshift-ai-41718_389289933}

- Resolves the following CVEs: [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}, [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/cve-2026-97054){: external}, [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/cve-2026-136270){: external}, [CVE-2026-84243](https://nvd.nist.gov/vuln/detail/cve-2026-84243){: external}, [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/cve-2026-86805){: external}, [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/cve-2026-95818){: external}, [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/cve-2026-8674){: external}, and [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/cve-2026-89092){: external}.
- Updates Go to version `1.27.4`.


### 10 November 2026, Version 417 - 417.1.7_383998828
{: #cl-add-ons-openshift-ai-41717_383998828}

- Resolves the following CVEs: [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/cve-2026-78659){: external}, [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/cve-2026-94440){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/cve-2026-111943){: external}, [CVE-2026-114406](https://nvd.nist.gov/vuln/detail/cve-2026-114406){: external}, [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/cve-2026-97030){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 28 October 2026, Version 417 - 417.1.6_380560813
{: #cl-add-ons-openshift-ai-41716_380560813}

- Resolves the following CVEs: [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/cve-2026-78669){: external}, [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/cve-2026-97031){: external}, [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/cve-2026-18374){: external}, [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/cve-2026-19542){: external}, [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/cve-2026-6368){: external}, [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/cve-2026-6791){: external}, [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/cve-2026-77117){: external}, [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/cve-2026-80489){: external}, [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/cve-2026-56866){: external}, [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/cve-2026-78663){: external}, [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/cve-2026-94439){: external}, [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/cve-2026-94448){: external}, and [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/cve-2026-97032){: external}.
- Updates Go to version `1.27.3`.


### 17 September 2026, Version 417 - 417.1.5_370985594
{: #cl-add-ons-openshift-ai-41715_370985594}

- Resolves the following CVEs: [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}, [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}, and [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/cve-2026-84303){: external}.
- Updates Go to version `1.26.6`.


### 10 August 2026, Version 417 - v417.1.4_361259329
{: #cl-add-ons-openshift-ai-v41714_361259329}

- Resolves the following CVEs: [GHSA-gcjh-h69q-9w9g](https://github.com/advisories/ghsa-gcjh-h69q-9w9g){: external}.
- Updates Go to version `1.26.5`.


### 03 August 2026, Version 417 - 417.1.3_359492531
{: #cl-add-ons-openshift-ai-41713_359492531}

- Resolves the following CVEs: [GO-2026-6061](https://pkg.go.dev/vuln/go-2026-6061){: external}, [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}, [CVE-2026-42504](https://nvd.nist.gov/vuln/detail/cve-2026-42504){: external}, [CVE-2026-42507](https://nvd.nist.gov/vuln/detail/cve-2026-42507){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}, and [CVE-2026-27145](https://nvd.nist.gov/vuln/detail/cve-2026-27145){: external}.
- Updates Go to version `1.26.4`.


### 09 June 2026, Version 417 - 417.1.2_346505437
{: #cl-add-ons-openshift-ai-41712_346505437}

- Resolves the following CVEs: [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/cve-2026-39883){: external}, [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/cve-2026-33811){: external}, [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}, [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/cve-2026-39836){: external}, [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}, and [CVE-2026-39882](https://nvd.nist.gov/vuln/detail/cve-2026-39882){: external}.
- Updates Go to version `1.25.10`.


### 18 May 2026, Version 417 - v417.1.1_339109167
{: #cl-add-ons-openshift-ai-v41711_339109167}

- Resolves the following CVEs: [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/cve-2026-25679){: external}, [CVE-2026-33211](https://nvd.nist.gov/vuln/detail/cve-2026-33211){: external}, [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/cve-2026-33186){: external}, [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/cve-2026-27139){: external}, [CVE-2026-27142](https://nvd.nist.gov/vuln/detail/cve-2026-27142){: external}, [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/cve-2026-32281){: external}, [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/cve-2026-32280){: external}, [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/cve-2026-32283){: external}, [CVE-2026-40161](https://nvd.nist.gov/vuln/detail/cve-2026-40161){: external}, [CVE-2026-40938](https://nvd.nist.gov/vuln/detail/cve-2026-40938){: external}, [CVE-2026-32289](https://nvd.nist.gov/vuln/detail/cve-2026-32289){: external}, [CVE-2026-25542](https://nvd.nist.gov/vuln/detail/cve-2026-25542){: external}, [CVE-2026-40923](https://nvd.nist.gov/vuln/detail/cve-2026-40923){: external}, and [CVE-2026-40924](https://nvd.nist.gov/vuln/detail/cve-2026-40924){: external}.
- Updates Go to version `1.25.9`.
- Installs Red Hat `openshift-ai` operator version `2.25.6`.


### 03 March 2026, Version 417 - v417.1.0_320919116
{: #cl-add-ons-openshift-ai-v41710_320919116}

- Resolves the following CVEs: [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/cve-2025-61727){: external}, [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/cve-2025-61729){: external}, [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/cve-2025-61726){: external}, [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/cve-2025-61730){: external}, [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/cve-2025-68121){: external}, [CVE-2026-0861](https://nvd.nist.gov/vuln/detail/cve-2026-0861){: external}, [CVE-2025-15281](https://nvd.nist.gov/vuln/detail/cve-2025-15281){: external}, and [CVE-2026-0915](https://nvd.nist.gov/vuln/detail/cve-2026-0915){: external}.
- Updates Go to version `1.25.7`.
- Installs Red Hat `openshift-ai` operator version `2.25.2`.


### 27 November 2025, Version 417 - 417.0.4_300761316
{: #cl-add-ons-openshift-ai-41704_300761316}

- Resolves the following CVEs: [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}, [CVE-2025-47906](https://nvd.nist.gov/vuln/detail/cve-2025-47906){: external}, [CVE-2025-61724](https://nvd.nist.gov/vuln/detail/cve-2025-61724){: external}, [CVE-2025-47912](https://nvd.nist.gov/vuln/detail/cve-2025-47912){: external}, [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/cve-2025-61723){: external}, [CVE-2025-58189](https://nvd.nist.gov/vuln/detail/cve-2025-58189){: external}, and [CVE-2025-58185](https://nvd.nist.gov/vuln/detail/cve-2025-58185){: external}.
- Updates Go to version `1.25.3`.


### 07 October 2025, Version 417 - 417.0.2_672
{: #cl-add-ons-openshift-ai-41702_672}

- Resolves the following CVEs: [CVE-2025-10725](https://nvd.nist.gov/vuln/detail/cve-2025-10725){: external}.
- Updates Go to version `1.24.4`.
- This build fixes the security issue found with Red Hat OpenShift AI operator where low-privileged attacker with access to an authenticated account could potentially escalate their access to a full cluster administrator 
- Installs Red Hat `openshift-ai` operator version `2.22.2`.


### 19 August 2025, Version 417 - 417.0.0_533
{: #cl-add-ons-openshift-ai-41700_533}

- Updates Go to version `1.23.11`.
- Installs Red Hat `openshift-ai` operator version `2.22.0`.
- Optionally installs NFD operator based on latest version available for channel `stable`.
- Optionally installs NVIDIA GPU operator based on latest version available for channel `stable`.
- Optionally installs Pipeline operator based on latest version available for channel `latest`.


## Version 416
{: #cl-add-ons-openshift-ai-416}


### 17 September 2026, Version 416 - v416.4.5_370992209
{: #cl-add-ons-openshift-ai-v41645_370992209}

[Default version]{: tag-green}

- Resolves the following CVEs: [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/cve-2026-33818){: external}, [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/cve-2026-39821){: external}, [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/cve-2026-46600){: external}, [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/cve-2026-56853){: external}, [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/cve-2026-56858){: external}, [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/cve-2026-56859){: external}, [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/cve-2026-56860){: external}, [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/cve-2026-56862){: external}, [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/cve-2026-84445){: external}, [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/cve-2026-84304){: external}, and [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/cve-2026-84303){: external}.
- Updates Go to version `1.26.6`.


### 10 August 2026, Version 416 - v416.4.4_361259301
{: #cl-add-ons-openshift-ai-v41644_361259301}

- Resolves the following CVEs: [GHSA-gcjh-h69q-9w9g](https://github.com/advisories/ghsa-gcjh-h69q-9w9g){: external}.
- Updates Go to version `1.26.5`.


### 03 August 2026, Version 416 - v416.4.3_359492487
{: #cl-add-ons-openshift-ai-v41643_359492487}

- Resolves the following CVEs: [GO-2026-6061](https://pkg.go.dev/vuln/go-2026-6061){: external}, [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/cve-2026-5450){: external}, [CVE-2026-42504](https://nvd.nist.gov/vuln/detail/cve-2026-42504){: external}, [CVE-2026-42507](https://nvd.nist.gov/vuln/detail/cve-2026-42507){: external}, [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/cve-2026-42505){: external}, [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/cve-2026-5435){: external}, [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/cve-2026-5928){: external}, [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/cve-2026-6238){: external}, and [CVE-2026-27145](https://nvd.nist.gov/vuln/detail/cve-2026-27145){: external}.
- Updates Go to version `1.26.4`.


### 09 June 2026, Version 416 - v416.4.2_346505672
{: #cl-add-ons-openshift-ai-v41642_346505672}

- Resolves the following CVEs: [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/cve-2026-39883){: external}, [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/cve-2026-33811){: external}, [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/cve-2026-33814){: external}, [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/cve-2026-39836){: external}, [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/cve-2026-4438){: external}, [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/cve-2026-4046){: external}, [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/cve-2026-4437){: external}, [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/cve-2026-39823){: external}, [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/cve-2026-39826){: external}, and [CVE-2026-39882](https://nvd.nist.gov/vuln/detail/cve-2026-39882){: external}.
- Updates Go to version `1.25.10`.


### 18 May 2026, Version 416 - v416.4.1_339109233
{: #cl-add-ons-openshift-ai-v41641_339109233}

- Resolves the following CVEs: [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/cve-2026-25679){: external}, [CVE-2026-33211](https://nvd.nist.gov/vuln/detail/cve-2026-33211){: external}, [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/cve-2026-33186){: external}, [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/cve-2026-27139){: external}, [CVE-2026-27142](https://nvd.nist.gov/vuln/detail/cve-2026-27142){: external}, [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/cve-2026-32281){: external}, [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/cve-2026-32280){: external}, [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/cve-2026-32283){: external}, [CVE-2026-40161](https://nvd.nist.gov/vuln/detail/cve-2026-40161){: external}, [CVE-2026-40938](https://nvd.nist.gov/vuln/detail/cve-2026-40938){: external}, [CVE-2026-32289](https://nvd.nist.gov/vuln/detail/cve-2026-32289){: external}, [CVE-2026-25542](https://nvd.nist.gov/vuln/detail/cve-2026-25542){: external}, [CVE-2026-40923](https://nvd.nist.gov/vuln/detail/cve-2026-40923){: external}, and [CVE-2026-40924](https://nvd.nist.gov/vuln/detail/cve-2026-40924){: external}.
- Updates Go to version `1.25.9`.
- Installs Red Hat `openshift-ai` operator version `2.25.6`.


### 27 November 2025, Version 416 - 416.3.1_300541549
{: #cl-add-ons-openshift-ai-41631_300541549}

- Resolves the following CVEs: [CVE-2025-23266](https://nvd.nist.gov/vuln/detail/cve-2025-23266){: external}, [CVE-2025-23267](https://nvd.nist.gov/vuln/detail/cve-2025-23267){: external}, [CVE-2025-47906](https://nvd.nist.gov/vuln/detail/cve-2025-47906){: external}, [CVE-2025-61724](https://nvd.nist.gov/vuln/detail/cve-2025-61724){: external}, [CVE-2025-47912](https://nvd.nist.gov/vuln/detail/cve-2025-47912){: external}, [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/cve-2025-61723){: external}, [CVE-2025-58189](https://nvd.nist.gov/vuln/detail/cve-2025-58189){: external}, and [CVE-2025-58185](https://nvd.nist.gov/vuln/detail/cve-2025-58185){: external}.
- Updates Go to version `1.25.3`.


### 07 October 2025, Version 416 - 416.3.0_671
{: #cl-add-ons-openshift-ai-41630_671}

- Resolves the following CVEs: [CVE-2025-10725](https://nvd.nist.gov/vuln/detail/cve-2025-10725){: external}.
- Updates Go to version `1.24.4`.
- This build fixes the security issue found with Red Hat OpenShift AI operator where low-privileged attacker with access to an authenticated account could potentially escalate their access to a full cluster administrator 
- Installs Red Hat `openshift-ai` operator version `2.22.2`.


### 12 September 2025, Version 416 - 416.2.5_598
{: #cl-add-ons-openshift-ai-41625_598}

- Resolves the following CVEs: [CVE-2025-8058](https://nvd.nist.gov/vuln/detail/cve-2025-8058){: external}.
- Updates Go to version `1.24.4`.


### 17 July 2025, Version 416 - 416.2.3_543
{: #cl-add-ons-openshift-ai-41623_543}

- Resolves the following CVEs: [CVE-2025-4673](https://nvd.nist.gov/vuln/detail/cve-2025-4673){: external}, and [CVE-2025-4802](https://nvd.nist.gov/vuln/detail/cve-2025-4802){: external}.
- Updates Go to version `1.23.11`.
- This build fixes the issue with workbench creation faced in Red Hat OpenShift AI 2.19.0 
- Installs Red Hat `openshift-ai` operator version `2.19.1`.


### 23 June 2025, Version 416 - 416.2.2_537
{: #cl-add-ons-openshift-ai-41622_537}

- Resolves the following CVEs: [CVE-2025-4802](https://nvd.nist.gov/vuln/detail/cve-2025-4802){: external}.
- Updates Go to version `1.23.10`.
- Installs Red Hat `openshift-ai` operator version `2.19.0`.


### 25 April 2025, Version 416 - 416.1.2_495
{: #cl-add-ons-openshift-ai-41612_495}

- Resolves the following CVEs: [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/cve-2025-22871){: external}, [CVE-2025-0395](https://nvd.nist.gov/vuln/detail/cve-2025-0395){: external}, and [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/cve-2025-22871){: external}.
- Updates Go to version `1.23.8`.


### 16 April 2025, Version 416 - 416.1.1_491
{: #cl-add-ons-openshift-ai-41611_491}

- Updates Go to version `1.23.8`.
- Installs Red Hat `openshift-ai` operator version `2.16.2`.


### 27 March 2025, Version 416 - 416.1.0_486
{: #cl-add-ons-openshift-ai-41610_486}

- Resolves the following CVEs: [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/cve-2025-22868){: external}.
- Updates Go to version `1.23.7`.
- Installs Red Hat `openshift-ai` operator version `2.16.1`.
- Resolves the following Prisma CVEs: [CVE-2024-45336](https://nvd.nist.gov/vuln/detail/cve-2024-45336){: external}, [CVE-2024-45341](https://nvd.nist.gov/vuln/detail/cve-2024-45341){: external}, and [CVE-2025-22866](https://nvd.nist.gov/vuln/detail/cve-2025-22866){: external}.


### 05 March 2025, Version 416 - 416.0.1_474
{: #cl-add-ons-openshift-ai-41601_474}

- Resolves the following CVEs: [CVE-2024-45338](https://nvd.nist.gov/vuln/detail/cve-2024-45338){: external}.
- Updates Go to version `1.23.6`.


### 03 March 2025, Version 416 - v416.4.0_320919164
{: #cl-add-ons-openshift-ai-v41640_320919164}

- Resolves the following CVEs: [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/cve-2025-61727){: external}, [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/cve-2025-61729){: external}, [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/cve-2025-61726){: external}, [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/cve-2025-61730){: external}, [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/cve-2025-68121){: external}, [CVE-2026-0861](https://nvd.nist.gov/vuln/detail/cve-2026-0861){: external}, [CVE-2025-15281](https://nvd.nist.gov/vuln/detail/cve-2025-15281){: external}, and [CVE-2026-0915](https://nvd.nist.gov/vuln/detail/cve-2026-0915){: external}.
- Updates Go to version `1.25.7`.
- Installs Red Hat `openshift-ai` operator version `2.25.2`.


### 21 January 2025, Version 416 - 416.0.0_424
{: #cl-add-ons-openshift-ai-41600_424}

- Updates Go to version `1.22.10`.
- Installs Red Hat `openshift-ai` operator version `2.13.1`.
- Optionally installs NFD operator based on latest version available for channel `stable`.
- Optionally installs NVIDIA GPU operator based on latest version available for channel `stable`.
- Optionally installs Pipeline operator based on latest version available for channel `latest`.
