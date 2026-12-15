# Backup & Restore Hotfixes for Version 2.12.2

This document lists all hotfixes available for IBM Storage Fusion Backup & Restore version 2.12.2.

## Overview

Hotfixes are cumulative patches that address specific issues in the Backup & Restore component. Each hotfix builds upon previous fixes and should be applied to both hub and spoke clusters.

## Hotfix hotfix-2.12.2.6 (Latest)

**Release Date:** December 15th, 2026

### Issues Fixed

1. OADP 1.4 only: Do not sync VolumeSnapshotContent objects that were mistakenly included in the Velero backup from S3 storage to the OpenShift cluster.

## Hotfix hotfix-2.12.2.5

**Release Date:** December 11th, 2026

### Issues Fixed

1. Backup includes VolumeSnapshotContent resources that should be excluded

## Hotfix hotfix-2.12.2.4

**Release Date:** July 21th, 2026

### Issues Fixed

1. Backup fails with error code ‘BMYBR0009, MessageSizeTooLargeError'
2. Restore using the default recipe fails to restore CRDs on the target cluster
3. Backup fails sporadically with error code ‘BMYBR0009, Failed backup etcd’

## Hotfix hotfix-2.12.2.3

**Release Date:** July 8th, 2026

### Issues Fixed

1. **VMs with Ceph RBD Block PVCs don’t boot up after being restored**
2. **Cancellation of Restore job deletes the target namespace**
3. **Velero repo maintenance jobs don’t run if BackupRepository name has more than 63 characters**
4. **Default recipe used for Restore job when a custom recipe was used for Backup**


## Hotfix hotfix-2.12.2.2

**Release Date:** May 10th, 2026

### Issues Fixed

1. **Handle transient network failure in check hook**
2. **Second hotfix for issue: Handle transient network failure in check hook**

# Hotfix hotfix-2.12.2.1

**Release Date:** May 7th, 2026

### Issues Fixed

1. **Handle transient network failure in check hook**

## Installation

### Required Files

Before applying the hotfix, download the following files:

- [`br-post-install-patch-2.12.2.sh`](br-post-install-patch-2.12.2.sh)
- [`br-2.12.2patch-offline-mirror.sh`](br-2.12.2patch-offline-mirror.sh)

### Installation Steps

The hotfix must be applied to **the hub and all spoke cluster** in your environment.

#### Step 1: Offline Image Mirroring (Air-Gapped Environments Only)

If your environment does not have direct internet access, mirror the hotfix images to your local registry before applying the hotfix.

**Prerequisites:**
- Authenticate to both source and destination registries:
  ```bash
  # Login to IBM Container Registry
  podman login cp.icr.io

  # Login to your local registry
  podman login <YOUR_LOCAL_REGISTRY>
  ```

**Execute the mirroring script:**
```bash
./br-2.12.2patch-offline-mirror.sh [ -hci | -sds ] <TARGET_PATH>
```

**Parameters:**
- `<TARGET_PATH>`: Your local registry path in format `$LOCAL_ISF_REGISTRY/$LOCAL_ISF_REPOSITORY`
- `-hci` (optional): Mirror only the images required for HCI deployments
- `-sds` (optional): Mirror only the images required for SDS deployments

If neither `-hci` nor `-sds` is specified, the images for both HCI and SDS deployments are mirrored.

**Examples:**
```bash
# Mirror images for both HCI and SDS
./br-2.12.2patch-offline-mirror.sh myregistry.example.com:5000/isf-images

# Mirror only the images required for HCI
./br-2.12.2patch-offline-mirror.sh -hci myregistry.example.com:5000/isf-images

# Mirror only the images required for SDS
./br-2.12.2patch-offline-mirror.sh -sds myregistry.example.com:5000/isf-images
```

> **Note:** Skip this step if your cluster has direct internet access.

#### Step 2: Apply the Hotfix

**Installation procedure:**

1. **Download the hotfix scripts** to your local system:
   ```bash
   # Verify the scripts are present
   ls -lh br-post-install-patch-2.12.2.sh
   ls -lh br-2.12.2patch-offline-mirror.sh
   ```

2. **Make the script executable:**
   ```bash
   chmod +x br-post-install-patch-2.12.2.sh
   ```

3. **Execute the hotfix script** with the appropriate deployment type flag:

   **For HCI deployments:**
   ```bash
   ./br-post-install-patch-2.12.2.sh -hci
   ```

   **For SDS deployments:**
   ```bash
   ./br-post-install-patch-2.12.2.sh -sds
   ```


## Prerequisites

- IBM Storage Fusion Backup & Restore version 2.12.2 must be installed
- Cluster administrator access (kubectl/oc CLI configured)
- For offline installations: Access to container registry for image mirroring

## Important Notes

- **Hotfixes are cumulative**: The latest hotfix includes all fixes from the previous hotfixes
- **Apply to all clusters**: Run the patch script on both hub and spoke clusters


## Support

For issues or questions regarding these hotfixes, please refer to the IBM Storage Fusion documentation or contact IBM Support.

## Related Files

- `br-post-install-patch-2.12.2.sh` - Main hotfix installation script
- `br-2.12.2patch-offline-mirror.sh` - Offline image mirroring script
