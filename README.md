# Azure Storage Security & Advanced — Trainer Notes and Demo Steps

**Learning outcome:** Students will choose a redundancy option, recover a blob, publish and cache a static website, replicate a file, restrict access, and verify storage activity.

## Lab preparation

Create a dedicated resource group named `rg-storage-lab`. Create three **Standard StorageV2** accounts with **LRS** and **hierarchical namespace disabled**. Replace `<suffix>` with a unique lowercase value.

| Account | Lab use |
|---|---|
| `stlabsrc<suffix>` | Blob recovery, replication source, security, monitoring, and private endpoint |
| `stlabdst<suffix>` | Replication destination |
| `stlabweb<suffix>` | Static website and Front Door |

Before class, assign the demo identity **Storage Blob Data Contributor** on the lab accounts. Prepare a test VM in a lab VNet, a second identity for the read-only test, and a Log Analytics workspace. Run the **private endpoint demo last** so the earlier exercises can use the portal from your workstation. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/common/secure-storage?utm_source=chatgpt.com)

## 1. LRS, ZRS, and GRS — Redundancy

**Explain.** Redundancy determines where Azure keeps copies of storage data.

| Option | Where Azure keeps copies | Choose it for |
|---|---|---|
| **LRS** | Three copies in one physical location in the primary region | Labs and reproducible data |
| **ZRS** | Copies across three availability zones in the primary region | Availability during a zone outage |
| **GRS** | Local copies in the primary region and asynchronous copies in a secondary region | Regional disaster recovery |

**Demo**

1. Open **Storage accounts → Create → Basics → Redundancy**.
2. Select **LRS**, **ZRS**, and **GRS** in turn. Ask students which option addresses a zone outage and which addresses a regional outage.
3. Open the source account’s **Redundancy** page and confirm it uses **LRS**. To show the secondary region live, open a temporary GRS account’s **Redundancy** page.

**Point to remember.** With GRS, access to secondary data requires failover. **RA-GRS** adds a readable secondary endpoint. Recent writes can be missing after an unplanned failover because geo-replication is asynchronous. [learn.microsoft.com](https://learn.microsoft.com/en-gb/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)

## 2. Soft Delete and Versioning — Recover a File

**Explain.** Soft delete keeps deleted data recoverable for a configured period. Versioning keeps earlier revisions when a blob changes.

**Demo**

1. Open **Source account → Data protection**. Enable **soft delete for blobs** for **7 days**. Keep versioning off for the first test.
2. Go to **Containers → + Container** and create `lab`. Upload `notes.txt` containing `Version 1`.
3. Delete `notes.txt`. In the container, enable **Show deleted blobs**, open the file, and select **Undelete**.
4. Return to **Data protection**, enable **versioning for blobs**, and save.
5. Change `notes.txt` to `Version 2` and upload it with **Overwrite** enabled. Open the blob’s **Versions** tab and promote the earlier version to the current version.

**Expected result.** The first test recovers the deleted blob. After the second test, downloading the current blob returns `Version 1`. Enable **container soft delete** separately when you also need to recover a deleted container. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-manage?utm_source=chatgpt.com)

## 3. Static Website Hosting — Publish a Page

**Explain.** Azure Storage can serve HTML, CSS, and JavaScript directly from the `$web` container.

**Demo**

1. Open **Website account → Static website → Enabled**.
2. Set **Index document name** to `index.html` and save.
3. Save the following as `index.html`, then upload it to **Containers → `$web`**.

```html
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>Azure Storage Lab</title></head>
  <body><h1>Hello from Azure Storage</h1></body>
</html>
```

4. Return to **Static website** and open the **Primary endpoint** in your browser.

**Expected result.** The homepage displays **Hello from Azure Storage**. Point out the `web.core.windows.net` hostname so students can identify the website endpoint in the next demo. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website?utm_source=chatgpt.com)

## 4. Azure CDN — Cache the Website with Azure Front Door

**Explain.** A CDN serves cacheable content from edge locations. Use **Azure Front Door Standard** for this demo. Azure CDN Standard from Microsoft (classic) retires on **30 September 2027**. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-cdn-comparison?utm_source=chatgpt.com)

**Demo**

1. Open **Front Door and CDN profiles → Create → Azure Front Door → Quick create**. Select **Standard**.
2. Choose **Storage (Static website)** as the origin type and select the website account. Enable **Caching** and create the profile.
3. Open the Front Door endpoint. Use `curl -I https://<front-door-endpoint>/index.html` to inspect the response headers. Repeat the request and look for a cache hit in `X-Cache`.
4. Change the heading to `Hello from Azure Front Door` and overwrite `index.html` in `$web`.
5. In the Front Door profile, choose **Purge cache**, select the endpoint, and purge `/` and `/index.html`. Reload after the purge takes effect.

**Expected result.** The Front Door endpoint serves the updated page. Front Door **Premium** supports Private Link to the static website origin when you need to keep the origin private. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/frontdoor/create-front-door-portal?tabs=quick\&utm_source=chatgpt.com)

## 5. Object Replication — Copy Blobs Between Accounts

**Explain.** Object replication asynchronously copies block blobs between containers in separate storage accounts. A replication rule defines the container pair.

**Demo**

1. In the destination account, create a private container named `replica`.
2. Under **Data protection**, enable **blob versioning on both accounts** and **blob change feed on the source account**.
3. Open **Source account → Object replication → Create replication rules**.
4. Select the destination account, map `lab` to `replica`, and save.
5. Upload `replication-test.txt` to `lab` **after** creating the rule.

**Expected result.** The source blob’s replication status eventually shows completion, and the file appears in `replica`. Use this demo to reinforce the difference between a container replication rule and account-level GRS. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-configure?tabs=portal\&utm_source=chatgpt.com)

## 6. Storage Security Best Practices — Test Least Privilege

**Explain.** Entra ID identifies the caller, Azure RBAC controls blob operations, and network settings control where requests can come from.

**Demo**

1. Open **Source account → Configuration**. Enable **Secure transfer required** and disable **Allow Blob anonymous access**.
2. Open **Containers → `lab` → Access control (IAM)**. Assign the second identity **Storage Blob Data Reader** at container scope.
3. Using that identity and Microsoft Entra authentication, download `notes.txt`, then attempt to upload a file. For portal testing, give the identity **Reader** on the storage account if it needs permission to navigate to the container.
4. After verifying that lab clients use Entra authentication, disable **Allow storage account key access** in **Configuration**.

**Expected result.** The read-only identity can download the file and is denied permission to upload. For temporary delegation, use a short-lived **user delegation SAS** scoped to the required operation. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/common/secure-storage?utm_source=chatgpt.com)

## 7. Monitoring Storage — Find Upload, Download, and Delete Events

**Explain.** Metrics show activity trends. Resource logs show individual requests, status codes, and authentication details.

**Demo**

1. Open **Source account → Monitoring → Diagnostic settings**. Select the **Blob** service and choose **Add diagnostic setting**.
2. Select `StorageRead`, `StorageWrite`, and `StorageDelete`. Send them to the lab **Log Analytics workspace** and save.
3. Upload, download, and delete a file named `monitor-test.txt`.
4. Open **Log Analytics workspace → Logs** and run the query after the events arrive.

```kusto
StorageBlobLogs
| where TimeGenerated > ago(30m)
| where Uri contains "monitor-test.txt"
| project TimeGenerated, OperationName, StatusCode, AuthenticationType
| order by TimeGenerated desc
```

5. Open **Storage account → Monitoring → Metrics**, select the **Blob** metric namespace, and chart **Transactions**.

**Expected result.** The query shows the generated requests. The metric chart shows aggregate activity. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/blobs/monitor-blob-storage?utm_source=chatgpt.com)

## 8. Private Endpoint for Storage — Verify Private Access

**Explain.** A private endpoint gives a storage subresource a private IP in the VNet. Private DNS lets clients keep using the normal storage hostname.

**Demo**

1. Open **Source account → Networking → Private endpoint connections → + Private endpoint**.
2. Select the source account and target subresource **`blob`**. Choose the lab VNet and subnet.
3. Enable integration with **`privatelink.blob.core.windows.net`**. Create the endpoint and verify that the connection is **Approved**.
4. From the lab VM, sign in to Azure CLI as the demo identity. Replace `YOUR_STORAGE_ACCOUNT` below with the actual source account name.

```bash
storage_account="YOUR_STORAGE_ACCOUNT"

nslookup "${storage_account}.blob.core.windows.net"

az storage blob list \
  --account-name "$storage_account" \
  --container-name lab \
  --auth-mode login \
  --output table
```

5. In **Networking**, disable **Public network access**. Repeat the blob-list command from the VM, then run the same command from a workstation outside the private network using the same identity.

**Expected result.** The VM resolves the hostname to the private endpoint IP and lists the blobs. The workstation’s request through the public endpoint is blocked. The `blob` subresource covers Blob Storage. Private access to the static website uses the separate `web` subresource. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints?utm_source=chatgpt.com)

**Class wrap-up.** Ask students to show three results: the recovered `notes.txt`, the replicated `replication-test.txt`, and the successful private blob-list command. Delete `rg-storage-lab` after class if it contains only lab resources.
