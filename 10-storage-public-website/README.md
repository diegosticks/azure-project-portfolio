# Provide Storage for the Public Website — Azure Blob Storage

Microsoft Learn exercise (Secure storage for Azure Files and Azure Blob Storage), AZ-104 storage block, completed December 3, 2026.

## What was built

Storage account **stgpublicwebsitecpm26** (StorageV2, Standard, East US, created 12/3/2026 2:43:42 AM) in resource group **rg-public-website-lab-10**, subscription Azure subscription 1. Created with geo-redundant storage, then changed to **Read-access geo-redundant storage (RA-GRS)** — primary East US Available, secondary West US Available.

Anonymous access enabled at the account level (Configuration blade: Allow Blob anonymous access = Enabled) and at the container level — container **public** set to **Blob (anonymous read access for blobs only)**.

Test file **delivery-bag.jpg** (146.51 KiB, image/jpeg, Block blob, Hot tier) uploaded to the public container and proven publicly reachable: opened from its blob URL in a browser tab with no sign-in, the image displayed.

## Data protection

- **Soft delete:** the file was deleted, then shown under "Show active and deleted blobs" with Status Deleted, then restored with Undelete and confirmed back active in the container (Lease state Available).
- **Blob versioning:** the original upload is preserved as a previous version — the Versions tab lists version 2026-12-03T09:04:45.4162098Z and the Properties pane confirms its Status is **PreviousVersion**.

Two honest findings, stated plainly: (1) the exercise specifies soft delete retention of 21 days, but the deleted-blob view shows Retention (days) 6, consistent with the 7-day default, not 21 — and there is no Data protection blade screenshot in the set to confirm the 21-day setting, so the retention is recorded as the 7-day default as shown; (2) the Versions tab screenshot lists only the previous-version row — the current version is not visible in that shot (the "Show deleted versions" toggle is off), so only that one version is claimed.

No credentials or SAS tokens appear in any screenshot.

![Storage account Overview](images/p10-01-storage-account-overview.png)
*stgpublicwebsitecpm26 Overview — rg-public-website-lab-10, East US, Standard, GRS at creation, StorageV2, Succeeded.*

![Redundancy blade](images/p10-02-redundancy-blade.png)
*RA-GRS selected — East US Primary Available, West US Secondary Available.*

![Configuration blade](images/p10-03-configuration-blade.png)
*Allow Blob anonymous access Enabled.*

![Container access level](images/p10-04-container-public-overview.png)
*Change access level dialog — Blob (anonymous read access for blobs only).*

![Uploaded file and URL](images/p10-05-uploadedfile-url.png)
*delivery-bag.jpg in the public container — Overview pane with its URL, Block blob, 146.51 KiB, Hot.*

![Image displayed from blob URL](images/p10-05-1-uploadedfile-image-display-browser.png)
*The image displayed from its blob URL in a browser tab, no sign-in.*

![Deleted blob view](images/p10-06-data-protection-blade.png)
*Container with Show active and deleted blobs — delivery-bag.jpg Status Deleted, Retention 6 days.*

![Restore proof](images/p10-07-restore-proof.png)
*Container after Undelete — delivery-bag.jpg back active, Lease state Available.*

![Versions tab](images/p10-08-versions-tab.png)
*Versions tab listing version 2026-12-03T09:04:45.4162098Z.*

![Version properties](images/p10-09-versions-details-previous.png)
*Properties pane for that version — Status PreviousVersion.*
