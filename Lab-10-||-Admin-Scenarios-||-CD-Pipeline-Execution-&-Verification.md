## 🎯 Objective
In this lab, you will learn how to create, configure, and execute a CD pipeline within **Buildpiper**.  
This includes application selection, pipeline setup, stage and job creation, and final workflow validation.

---

## 🚀 Step 1: Add Deploy Stage

Click **Add New Stage** to create a second stage for deployment.

In the **Stage Details**, enter:

| Field | Value |
|--------|--------|
| **Stage Name** | `Deploy` |
| **Approval Required** | No |

> **Action:** Click **Add** to finalize.

![Add Deploy Stage](https://github.com/user-attachments/assets/e0125445-6240-4cbe-af2a-8ea861c9cd6e)
.
![alt](https://github.com/user-attachments/assets/0118a5d5-8ce2-4825-bf02-f4140836c7c2)

---

## ⚡ Step 2: Add Deploy Job

Under the `Deploy` stage, click **Add New Job** and configure the deployment details:

| Field | Description | Example |
|--------|--------------|----------|
| **Job Type** | Type of job | `Deploy` |
| **To Environment** | Target deployment environment | `devopsatra-dev` |
| **Services** | Select services | `frontend-app` |
| **Artifact Source** | Specify source | `Generated` |
| **Deployment Strategy** | Choose rollout method | `Rolling` |
| **Validate Deployment Success** | Enable | ✅ Yes |
| **Terminate on Failure** | Enable | ✅ Yes |

> **Action:** Click **Add** to save this job.

![Deploy Job Type](https://github.com/user-attachments/assets/781ea444-c5fd-4387-a0e2-1a9b30a4be2f)
.
![Deploy Job Configuration](https://github.com/user-attachments/assets/3fd674d8-fd7c-474d-842d-1b066cec2135)
.
![alt](https://github.com/user-attachments/assets/68f530dc-20e5-41dc-a022-7408e73bc32c)
.
![alt](https://github.com/user-attachments/assets/801dd634-6368-416e-a85f-c5fb7ffd9891)

---

## 💡 Step 3: Save the Pipeline Workflow

Once both `Build` and `Deploy` stages are created and configured, click on:
> **Save Workflow**

Your pipeline is now ready for execution.

![Save Workflow](https://github.com/user-attachments/assets/39100299-573b-493a-8c8e-86baa395cc8d)

---

## ✅ Step 4: Pipeline Verification

Return to the **Pipeline Overview** screen to see your newly created pipeline.  
You can trigger it manually for execution and monitor each stage and job’s progress from this interface.

![Pipeline Verification](https://github.com/user-attachments/assets/f9a46775-03c2-45ae-bee2-00114db00b85)

---

## 🧾 Summary

You have successfully:
1. Selected an application and created a new pipeline.  
2. Configured **Build** and **Deploy** stages with job definitions.  
3. Saved and verified the pipeline workflow.

Your CI/CD pipeline is now ready for execution and future automation enhancements.

---