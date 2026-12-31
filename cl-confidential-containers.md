---

copyright:
  years: 2024, 2026

lastupdated: "2026-12-29"


keywords: change log, version history, Confidential containers

subcollection: openshift

---

{{site.data.keyword.attribute-definition-list}}




# Confidential containers
{: #cl-confidential-containers}


Review the version history for Confidential containers.
{: shortdesc}


## Version 20261123-19-rhel10-hardened
{: #cl-confidential-containers-20261123-19-rhel10-hardened}


### 04 December 2026, Version 20261123-19-rhel10-hardened
{: #cl-confidential-containers-20261123-19-rhel10-hardened-release-notes}

- Public file name for the hardened image published in build 20261123-19. The RHEL 10 based image is now available as rhel10-podvm-hardened-20261123-19.qcow2, with the same SHA256 as rhel9-podvm-hardened-20261123-19.qcow2, which was published earlier with a rhel9 prefix although the image is RHEL 10 based. No changes were made to the image contents. latest-hardened.txt now contains rhel10-podvm-hardened-20261123-19.qcow2. Use rhel10-podvm-hardened-20261123-19.qcow2; rhel9-podvm-hardened-20261123-19.qcow2 remains in the podvm-image bucket unchanged. RHEL 10 based images use the rhel10 prefix.
- `rhel10-podvm-hardened-20261123-19.qcow2`


### 04 December 2026, Version 20261123-19-rhel10
{: #cl-confidential-containers-20261123-19-rhel10}

- Public file name for the standard image published in build 20261123-19. The RHEL 10 based image is now available as rhel10-podvm-20261123-19.qcow2, with the same SHA256 as rhel9-podvm-20261123-19.qcow2, which was published earlier with a rhel9 prefix although the image is RHEL 10 based. No changes were made to the image contents. latest.txt now contains rhel10-podvm-20261123-19.qcow2. Use rhel10-podvm-20261123-19.qcow2; rhel9-podvm-20261123-19.qcow2 remains in the podvm-image bucket unchanged. RHEL 10 based images use the rhel10 prefix.
- `rhel10-podvm-20261123-19.qcow2`


### 24 November 2026, Version 20261123-19-hardened
{: #cl-confidential-containers-20261123-19-hardened}

- Security update: Migrates base OS from RHEL 9 to RHEL 10 to provide the updated glibc required for modernized PodVM runtime binaries. Enables root filesystem dm-verity integrity protection (documentation forthcoming), significantly expands CIS Level 1 compliance controls, and delivers critical CVE and security remediation across base packages. supersedes hardened 2026112017
- `rhel9-podvm-hardened-20261123-19.qcow2`


### 24 November 2026, Version 20261123-19
{: #cl-confidential-containers-20261123-19}

- Security update: Migrates base OS from RHEL 9 to RHEL 10 to provide the updated glibc required for modernized PodVM runtime binaries. Enables root filesystem dm-verity integrity protection (documentation forthcoming), significantly expands CIS Level 1 compliance controls, and delivers critical CVE and security remediation across base packages. supersedes standard 2026111817
- `rhel9-podvm-20261123-19.qcow2`


## Version 20261102-02-hardened
{: #cl-confidential-containers-20261102-02-hardened}


### 03 November 2026, Version 20261102-02-hardened
{: #cl-confidential-containers-20261102-02-hardened-release-notes}

- Fixes scratch-space (ENOSPC) bug that limited the size of containers that can run on the PodVM. The previous latest images (20261021-03 standard and hardened) have this limit; this image removes it and permits much larger container pulls (over 6 GB uncompressed). Hardened image: SSH masked and disabled; all 7 hardened tests passed
- `rhel9-podvm-hardened-20261102-02.qcow2`


### 03 November 2026, Version 20261102-02
{: #cl-confidential-containers-20261102-02}

- Fixes scratch-space (ENOSPC) bug that limited the size of containers that can run on the PodVM. The previous latest images (20261021-03 standard and hardened) have this limit; this image removes it and permits much larger container pulls (over 6 GB uncompressed). Uptycs 5.22.1.14 TLS enrollment and CDH attestation confirmed; payload=1.10.3; SSH enabled for debugging; 22 PASS / 0 FAIL / 1 SKIP (dm-verity expected)
- `rhel9-podvm-20261102-02.qcow2`


## Version 20261021-03-hardened
{: #cl-confidential-containers-20261021-03-hardened}


### 22 October 2026, Version 20261021-03-hardened
{: #cl-confidential-containers-20261021-03-hardened-release-notes}

- All 7 hardened tests passed
- `rhel9-podvm-hardened-20261021-03.qcow2`


### 22 October 2026, Version 20261021-03
{: #cl-confidential-containers-20261021-03}

- Uptycs 5.22.1.14; payload=1.10.3 + validated-0922 binaries; 22/24 tests passed (2 skipped: dm-verity not active, known non-issue)
- `rhel9-podvm-20261021-03.qcow2`


## Version 20260822-01-hardened
{: #cl-confidential-containers-20260822-01-hardened}


### 23 August 2026, Version 20260822-01-hardened
{: #cl-confidential-containers-20260822-01-hardened-release-notes}

- Uptycs 5.19.0.21 ca.crt fix — All 7 hardened tests passed
- `rhel9-podvm-hardened-20260822-01.qcow2`


### 23 August 2026, Version 20260822-01
{: #cl-confidential-containers-20260822-01}

- Uptycs 5.19.0.21 ca.crt fix — All 18 tests passed
- `rhel9-podvm-20260822-01.qcow2`


## Version 20260604-05-hardened
{: #cl-confidential-containers-20260604-05-hardened}


### 04 June 2026, Version 20260604-05-hardened
{: #cl-confidential-containers-20260604-05-hardened-release-notes}

- Resolved configuration issues affecting the attestation workflow
- Enhanced compatibility with Intel Trust Authority attestation service
- Improved reliability of confidential data hub (CDH) endpoint access
- Enhanced security with SSH disabled
- `rhel9-podvm-hardened-20260604-05.qcow2`


### 04 June 2026, Version 20260604-05
{: #cl-confidential-containers-20260604-05}

- Resolved configuration issues affecting the attestation workflow
- Enhanced compatibility with Intel Trust Authority attestation service
- Improved reliability of confidential data hub (CDH) endpoint access
- `rhel9-podvm-20260604-05.qcow2`


## Version 20260319-02
{: #cl-confidential-containers-20260319-02}


### 19 March 2026, Version 20260319-02
{: #cl-confidential-containers-20260319-02-release-notes}

- Fixing systemd startup error in the image provided as feedback.
- `rhel9-podvm-hardened-20260319-02.qcow2`


## Version 20260318-10
{: #cl-confidential-containers-20260318-10}


### 18 March 2026, Version 20260318-10
{: #cl-confidential-containers-20260318-10-release-notes}

- Correcting image with ssh disabled. Previous still had SSH.
- `rhel9-podvm-hardened-20260318-10.qcow2`


## Version 20260312-07-hardened
{: #cl-confidential-containers-20260312-07-hardened}


### 12 March 2026, Version 20260312-07-hardened
{: #cl-confidential-containers-20260312-07-hardened-release-notes}

[Default version]{: tag-green}

- Initial production release of hardened PodVM images for Confidential Containers
- RHEL 9.7 based image with enhanced security hardening
- SSH access disabled for maximum security
- Supports IBM Cloud VPC infrastructure
- Compatible with OpenShift sandboxed containers operator
- Recommended for production workloads requiring strict security posture
- `rhel9-podvm-hardened-20260312-07.qcow2`


## Version 20260303-01
{: #cl-confidential-containers-20260303-01}


### 03 March 2026, Version 20260303-01
{: #cl-confidential-containers-20260303-01-release-notes}

[Default version]{: tag-green}

- Initial production release of standard PodVM images for Confidential Containers
- RHEL 9.7 based image with SSH access enabled for debugging
- Supports IBM Cloud VPC infrastructure
- Compatible with OpenShift sandboxed containers operator
- `rhel9-podvm-20260303-01.qcow2`
