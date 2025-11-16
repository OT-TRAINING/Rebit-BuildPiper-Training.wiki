## 🎯 Objective
In this lab, you will learn how to create, configure, and execute a CI pipeline within **Buildpiper**.  
This includes application selection, pipeline setup, stage and job creation, and final workflow validation.

---

## 🧭 Step 1: Open the Application Menu

Navigate to the **Application** menu from the left sidebar on the Buildpiper dashboard.  
This menu lists all the applications configured under your project.

> **Action:** Click on **Application** to open the application summary view.

![Application Menu](https://github.com/user-attachments/assets/4b8e38fb-6885-4185-b6ec-ee72f1e1a9e0)

---

## ⚙️ Step 2: Navigate to Pipeline Overview

Once inside your application, navigate to:
> **devopsastra-application → Pipeline Overview**

This view displays all pipelines associated with the application.

![Pipeline Overview](https://github.com/user-attachments/assets/9483dd87-b21b-438a-84ff-22c7673a8ec5)

---

## ➕ Step 3: Add a New Pipeline

If you haven’t created any pipeline yet, the page will be empty.

> **Action:** Click on **+ Add Pipeline** to begin creating a new one.

![Add Pipeline](https://github.com/user-attachments/assets/f41c2979-26c0-497f-bc0f-b38c18a19d27)

---

## 🏗️ Step 4: Configure Basic Pipeline Details
Fill out the pipeline configuration form with the following details:

| Field | Description | Example |
|--------|--------------|----------|
| **Pipeline Name** | Enter a unique name for your pipeline | `devopsastra-pipeline` |
| **Pipeline Version** | Select version type | `Version 2` |
| **Retention Count** | Number of past runs to retain | `10` |
| **Pipeline Execution Via** | Select how the pipeline should run | `Both` |
| **Trigger Type** | Choose manual or automated trigger | `Manual` |

- Keep other settings **disabled** unless required.
- Optionally, add a **Tag** for better identification, e.g., `devopsastra`.

> **Action:** Click **Save Basic Info** to finalize and create your pipeline.

![Setup Pipeline](https://github.com/user-attachments/assets/c6d7cf20-8676-467f-9bae-3b66d37c28ba)

---

## 🧱 Step 5: Add Your First Stage
After saving, you’ll be redirected to the **Pipeline Canvas**.

> **Action:** Click on **Add New Stage** to begin defining the first stage of your workflow.

![Add New Stage](https://github.com/user-attachments/assets/276f0cdc-46c6-4fb5-b9b1-3f0a72e493bf)

---

## 🧰 Step 6: Configure the Build Stage
In the **Stage Details** form, enter:

| Field | Value |
|--------|--------|
| **Stage Name** | `Build` |
| **Approval Required** | No |

> **Action:** Click **Update** to save the Build stage.

![Stage Details](https://github.com/user-attachments/assets/833f4344-4605-4eb6-b6c8-50a382e2deb2)

---

## 🪜 Step 7: Add a Job to the Build Stage

Now that your stage is created:
> **Action:** Click **Add New Job** under the `Build` stage to define your job.

![Add Job in Build Stage](https://github.com/user-attachments/assets/7464dbed-039e-4ea8-bdac-6bc6f603bcc9)

---

## 🔧 Step 8: Configure the Build Job

Fill out the job configuration as shown:

| Field | Description | Example |
|--------|--------------|----------|
| **Job Type** | Select job type | `Build` |
| **From Environment** | Choose the environment | `devopsatra-dev` |
| **Services** | Select services | `frontend-app` or `All` |
| **Docker Cache** | Enable | ✅ Enabled |
| **Terminate on Failure** | Ensure pipeline stops if job fails | ✅ Yes |

> **Action:** Click **Add** to save the Build job.

![Build Job Configuration](https://github.com/user-attachments/assets/fd9b75ba-6862-48ec-b6f7-68d1d5d3c5b9)

---

## 💡 Step 11: Save the Pipeline Workflow

Once `Build` stages are created and configured, click on:
> **Save Workflow**

Your pipeline is now ready for execution.

![Save Workflow](https://github.com/user-attachments/assets/9dd491c8-a34e-4f60-887d-7217a0ef20f8)

---

## 🧾 Summary

You have successfully:
1. Selected an application and created a new pipeline.  
2. Configured **Build** stages with job definitions.  
3. Saved and verified the pipeline workflow.

Your CI pipeline is now ready for execution and future automation enhancements.

---