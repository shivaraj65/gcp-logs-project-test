# Cross-Project Log Routing in Google Cloud (Cloud Run → Logging Project)

## Overview

This document explains how to route logs from an application project (**Project A**) to a centralized logging project (**Project B**) using Google Cloud Log Router sinks.

The setup is tested using **Cloud Run** for simplicity, but the same approach applies to **GKE workloads** with minor filter changes.

---

## Architecture

* **Project A (Application Project)**

  * Hosts the application (Cloud Run / GKE)
  * Generates logs
  * Contains the Log Router sink

* **Project B (Logging Project)**

  * Centralized location for logs
  * Receives logs via sink
  * Stores and allows querying via Logs Explorer

---

## Step 1: Deploy Application (Cloud Run)

Deploy a Cloud Run service in Project A.

```bash
gcloud run deploy log-test \
  --image=<YOUR_ARTIFACT_IMAGE> \
  --region=asia-south1 \
  --allow-unauthenticated
```

### Verify Logs

1. Go to **Logging → Logs Explorer** in Project A
2. Use filter:

```text
resource.type="cloud_run_revision"
```

3. Hit the Cloud Run endpoint to generate logs

---

## Step 2: Create Log Sink in Project A

Create a sink to route logs to Project B.

### Filter used (Cloud Run)

```text
resource.type="cloud_run_revision"
```

### Optional: Restrict to specific service

```text
resource.type="cloud_run_revision"
resource.labels.service_name="YOUR_SERVICE_NAME"
```

### Sink Destination

```
logging.googleapis.com/projects/PROJECT_B
```

### UI Steps

1. Go to **Logging → Logs Router**
2. Click **Create Sink**
3. Enter:

   * Sink Name
   * Destination: **Cloud Logging bucket in another project**
   * Target Project: Project B
4. Add filter
5. Create sink

![Step 2-A: Create Sink](step-2-a.png)
![Step 2-B: Configure Sink](step-2-b.png)

---

## Step 3: Get Sink Service Account

After creating the sink:

1. Open the sink
2. Copy **Writer Identity**

Example:

```
service-123456789@gcp-sa-logging.iam.gserviceaccount.com
```

> ⚠️ Important: Use only the email, do NOT include `serviceAccount:` prefix

![Step 3-A: Sink Details](step-3-a.png)
![Step 3-B: Writer Identity](step-3-b.png)

---

## Step 4: Grant Permissions in Project B

The sink uses its own service account to write logs.

### Steps:

1. Go to **Project B**
2. Navigate to **IAM & Admin → IAM**
3. Click **Grant Access**
4. Add:

   * **Principal**: Sink service account
   * **Role**: `Logs Bucket Writer`

### Role:

```
roles/logging.bucketWriter
```

![Step 4-A: Grant Access](step-4-a.png)
![Step 4-B: Add Role](step-4-b.png)

---

## Step 5: Generate New Logs

Sinks do **not** route historical logs.

Trigger new logs by:

* Hitting Cloud Run endpoint
* Sending requests to your service

---

## Step 6: Verify Logs in Project B

1. Go to **Logging → Logs Explorer** in Project B
2. Use:

```text
resource.type="cloud_run_revision"
```

3. Adjust time range if needed (e.g., Last 1 hour)

![Step 6-A: Logs in Project B](step-6-a.png)

---

## Expected Result

Logs from Project A should now appear in Project B.

They behave like native logs but include metadata from the source project.

---

## GKE Adaptation (Optional)

To use this setup for **GKE logs**, replace the filter:

### Instead of:

```text
resource.type="cloud_run_revision"
```

### Use:

```text
resource.type="k8s_container"
```

### Optional filtering:

```text
resource.labels.cluster_name="YOUR_CLUSTER"
resource.labels.namespace_name="YOUR_NAMESPACE"
```

---

## Common Issues & Fixes

### 1. Logs not appearing in Project B

* Ensure IAM role is assigned correctly
* Wait ~30–60 seconds
* Generate fresh logs

---

### 2. IAM Error while adding principal

* Use only service account email
* Do not include `serviceAccount:` prefix

---

### 3. Sink created but no logs flowing

* Filter too restrictive
* No new logs generated after sink creation

---

### 4. Wrong destination

* Ensure sink points to correct project:

```
logging.googleapis.com/projects/PROJECT_B
```

---

## Summary

* Logs originate in Project A
* Sink routes logs using a filter
* Sink service account writes to Project B
* IAM permission is mandatory
* Logs appear in Project B Logs Explorer

---
 
## Notes

* This setup is identical for Cloud Run and GKE (only filter changes)
* Best practice is to restrict filters to avoid unnecessary log routing

---
