## Objective

In this lab, you’ll learn how to **create and configure environments** (like DEV, QA, STAGING, and PROD) inside BuildPiper.  
An environment defines where your services will be **built**, **tested**, and **deployed**, each linked to a Infrastructure and isolated namespace.

By the end of this lab, you’ll know how to:
- Add new environments under an application
- Assign clusters, namespaces, and registries
- Enable or disable manual build/deploy
- Verify environment creation under "Environment Overview"

## Step-by-Step Process

### Step 1: Let's create our first environment
- From the BuildPiper dashboard, select your target application i.e; `<team-name>-application`.
- Once selected the application, navigate to the Environment Overview section.

<img width="2163" height="662" alt="Screenshot 2025-11-15 at 1 18 56 PM" src="https://github.com/user-attachments/assets/cca4f098-cb25-47c2-b74e-6747401ae44c" />


### Step 2: Click + Add Environment
- To create a new environment, click on the “+ ADD ENVIRONMENT” button located at the center of the Environment Overview screen.
- In this demo, we will use Dev & QA environment as a Master Type.
- Select the Master env type now as `DEV`


> 💡 **Tip:**  
> Usually, teams start with a DEV environment first to test deployments before moving to QA or PROD.

<img width="2163" height="662" alt="Screenshot 2025-11-15 at 1 18 56 PM" src="https://github.com/user-attachments/assets/e8501f99-6dbc-4253-9f87-dfbcc0b98ec8" />


---

### Step 3: Choose Environment Type

- In the “Add Environments” window, start by selecting the **Environment Type**.  
- In the training we will go with two master env types `Dev & QA`


> 💡 **Tip:**  
> Usually, teams start with a DEV environment first to test deployments before moving to QA or PROD.

![step3](https://github.com/user-attachments/assets/02577b80-3299-4a0f-8603-3d7a4c926291)

---

### Step 4: Enter Environment Name
- Enter environment name as `<yourteamname-dev>`
- The name helps identify environments when building or deploying services.

![step4](https://github.com/user-attachments/assets/0379fe14-9700-418c-b01c-c656ddc93120)

---

### Step 5: Configure Build & Deploy Options

Enable or disable manual build/deploy controls:
- **Allow Manual Build:** Turn ON to allow developers to trigger builds manually.
- **Allow Manual Deploy:** Turn ON to enable manual deployments.
- **Enable Hyper Build:** Optional — usually left OFF unless your org uses hyper build mode.

 *These switches let you control who can trigger pipelines directly.*

---

### Step 6: Select Cluster and Namespace

- Select the cluster as `rebit-training-k8s-cluster`.
- Next, select the **Namespace** where all deployments for this environment i.e; `<yourteamname-dev>`.

>  BuildPiper uses these two fields to map environments directly to your infrastructure.

![step6](https://github.com/user-attachments/assets/98ffa2b3-2e48-4ded-8c3a-c6f3c51ae711)

---

### Step 7: Select Registry

- Select the Docker image registry where your service images will be pushed.  
- Select `bp-nexus`.


![step7](https://github.com/user-attachments/assets/1357c8ee-f1a5-41df-95bb-72baa8ee4331)

---

### Step 8: Add Optional Integrations (Vault & Sonar Tokens)

- If your organization uses **Vault** (for secrets) or **Sonar** (for code quality scanning), you can attach their tokens here.  
- If not required, you may skip these fields.

---

### Step 9: Save Configuration

- Save the environment configuration.
- This creates your new environment and attaches it to the selected cluster and registry under your team application.

![step9](https://github.com/user-attachments/assets/0081ec3f-6f25-46f6-b47e-0ec7d7cb757c)

---

### Step 10: Verify Environment Creation & Search for Environments

- After saving, you’ll be redirected back to the **Environment Overview** screen.  
- Your newly created environment `<yourteamname-dev>` will now appear in the list.

You can:
- View cluster, type, and namespace info at a glance  
- Edit configuration (🖋️) if any changes are needed  
- Delete the environment (🗑️) if it’s no longer required  

Use the **search bar** at the top of the Environment Overview to quickly find an environment by name (e.g., typing “dev” or “qa”).


<img width="2163" height="752" alt="image" src="https://github.com/user-attachments/assets/4f0241e3-f99a-49f9-a7a7-f9d5b92957b3" />
---

# ✅ Final Result

You’ve successfully created a new environment within BuildPiper.  
This environment is now linked to a cluster and ready to host your microservices’ build and deployment configurations.

You can now:
- Build and deploy services into this environment
- Manage environment-level resources
- Track all environments from one unified screen

---

# Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Go to Environment Overview | Access your application’s environment list |
| 2 | Add Environment | Click the + button to create a new one |
| 3–4 | Select Type & Name | Choose environment type and enter name |
| 5 | Configure Options | Toggle build/deploy permissions |
| 6–7 | Select Cluster, Namespace, Registry | Define where and how it will run |
| 8 | Add Integrations | (Optional) Add Vault/Sonar tokens |
| 9 | Save Changes | Create environment |
| 10 | Verify & Search | Confirm setup and locate environments easily |

---

# 💡 Tips for New Students

- Always start with **DEV** before setting up **QA** or **PROD**.  
- Make sure your selected **Cluster and Namespace** are pre-configured in Kubernetes.  
- Use consistent naming conventions — e.g., `rebit-dev`, `rebit-qa`, `rebit-prod`.  
- Enable **Manual Build and Deploy** during early setup for testing purposes.  
- Later, once automation is in place, you can disable manual triggers.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Environment Setup Workflow  



