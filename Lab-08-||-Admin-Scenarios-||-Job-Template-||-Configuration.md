## 🎯 Objective
This lab focuses on **creating and managing Job Templates** in BuildPiper.  
A Job Template defines the sequence of actions (build, deploy, promote, rollback, etc.) that drive CI/CD workflows.  

By completing this lab, you’ll learn how to:
- Create a new job template  
- Clone existing templates  
- Manage and reorder job steps visually  
- Add, edit, or delete specific job stages  

---

# Step-by-Step Process

---

## Step 1: Navigate to the Job Templates Section

From the BuildPiper sidebar, navigate to **Application → Job Templates**.  
This section contains all pre-configured templates used for CI/CD automation across environments.

Here you can:
- View existing templates (e.g., *BUILDWITHBUILDPIPER-OT-MS-V2*)  
- See who last modified each template  
- Identify the current default template  

![step1](https://github.com/user-attachments/assets/bc0f49bf-0a7c-466c-b6a4-43913d10cca3)

---

## Step 2: Click “Create New” to Add a Template

To create your own Job Template, click the **“+ CREATE NEW”** button in the top-right corner of the Job Template dashboard.

![step2](https://github.com/user-attachments/assets/63a84f17-d6f5-4778-95a6-7d0c1a145676)

---

## Step 3: Configure Template Basic Details

A new setup window will appear. You’ll now define the template’s structure.

1. **Step 1 – Template Cloning Option:**  
   Enable the switch to choose whether you want to **clone** an existing default template (recommended for beginners).  

2. **Step 2 – Enter Template Name:**  
   Example: `rebit-training`

3. **Step 3 – Enter Template Description:**  
   Example: `This Job Template is designed for Rebit-Training builds and deployments.`

4. **Step 4 – Job Types:**  
   BuildPiper provides the following job types:
   - 🧩 Build Job  
   - 🚀 Deploy Job  
   - 🔄 Promote Job  
   - ↩️ Rollback Job  
   - ☁️ API Call Job  
   - 🧾 Jira Ticket Job  
   - ⚙️ Deploy ConfigMaps Job  
   - 🔐 Deploy Secrets Job  

Once filled, click **Save** to finalize.

![step3](https://github.com/user-attachments/assets/b8154759-50e0-4783-bd9f-6999df7f0060)

---

## Step 4: Confirmation Message

After saving, you’ll see a **success notification** —  
✅ *“Job Template created successfully.”*

Your new template (e.g., `REBIT-TRAINING`) will now appear in the list of available templates.

![step4](https://github.com/user-attachments/assets/83cd650b-c62e-41e0-89c7-3f682eac332e)

---

## Step 5: Manage Existing Templates

Each template card displays:
- Template Name  
- List of configured jobs  
- Last activity and author information  

To **Edit** or **Delete** a template:
- Click on the **three-dot menu (⋮)** on the top-right of the card.  
- Choose **Edit** to modify or **Delete** to remove.

![step5](https://github.com/user-attachments/assets/185deb56-1365-4fa4-b41e-6ca9b75dd861)

---

## Step 6: Edit the Template

When you click **Edit**, BuildPiper opens a **visual job editor** — known as the **Job Template Canvas**.

Here, you can:
- View all job categories (Build, Deploy, Promote, Rollback, etc.)
- Manage steps within each job visually

![step6](https://github.com/user-attachments/assets/8b0d4261-c478-43c0-b24c-c16f837c5bf6)

---

## Step 7: Explore and Rearrange Steps

Each job (e.g., **Build Job**, **Deploy Job**) contains several predefined steps.  
You can:
- Drag and drop steps to reorder execution flow  
- Add or remove steps as per your build/deployment strategy  
- View standard actions such as:
  - `clone_repo`
  - `pre_hook`
  - `build_image`
  - `push_image`
  - `image_cleanup`
  - `post_hook`

> 💡 **Tip:**  
> The sequence of steps directly influences the behavior of the pipeline.  
> Ensure dependencies (like cloning before building) remain logically ordered.

---

## Step 8: Add New Steps (Optional)

At the bottom of the job section, click **“+ Add New Step”** to introduce a new command or integration.  
This can be used to:
- Add a custom validation step  
- Integrate third-party tools  
- Extend the job workflow for advanced scenarios  

![step8](https://github.com/user-attachments/assets/0159c837-1dc6-4134-91ee-3add894d9c41)

---

## Step 9: Add Extensive CI Steps

After adding new steps in the previous section, we’ll now include additional **security scans** in the Build Job — such as **Trivy** for image scanning and **Gitleaks** for credentials scanning.

---

### 🧩 Step 9.1 – Search for a Step

Navigate to your **Build Job** section and click **Add New Step**.  
In the search bar, type the step name you want to add — for example, `trivy`.

> **Tip:** You can filter steps by category or keyword for faster access.

![step9-1](https://github.com/user-attachments/assets/6bb58f29-a3ea-42ae-a0b8-5db97bb589a7)

---

### ⚙️ Step 9.2 – Select the Step

Once search results appear, locate the **Trivy Image Scanning Step** and click **+ Select Step**.  
This action loads the configuration form for that step on the right side of the screen.

![step9-2](https://github.com/user-attachments/assets/fd5f463c-6fdb-442f-ab67-da670f0790db)

---

### 🧾 Step 9.3 – Configure Step Parameters

Fill in the required parameters according to your scanning policy:

| Field | Example / Recommendation |
|--------|--------------------------|
| **VALIDATION_FAILURE_ACTION** | `WARNING` |
| **SCAN_SEVERITY** | `HIGH,CRITICAL` |
| **FORMAT_ARG** | `--format template --template @/contrib/html.tpl` |
| **OUTPUT_ARG** | `-o trivy-report.html` |
| **WORKSPACE** | `/bp/workspace` |

> **Action:** Click **Save** to add the step.

![step9-3](https://github.com/user-attachments/assets/c6b0008e-03c6-4e47-9dad-7bd77f99feca)

---

### 🔒 Step 9.4 – Add Another Step (Gitleaks)

You can now add another step to the same job — for example, `Gitleaks Creds Scanning Step`.

Search for `gitleaks` in the search bar and click **Select Step** when it appears.

![step9-4](https://github.com/user-attachments/assets/01ae8869-dc31-4b2b-90c4-b1718dc6ea55)

---

### 🧰 Step 9.5 – Configure Gitleaks Step

Fill the fields according to your setup:

| Field | Example |
|--------|----------|
| **VALIDATION_FAILURE_ACTION** | `WARNING` |
| **FORMAT_ARG** | `json` |
| **OUTPUT_ARG** | `gitleaks.json` |
| **WORKSPACE** | `/bp/workspace` |

> Click **Save** once done to add this second scanning step.

![step9-5](https://github.com/user-attachments/assets/a98b53f3-d1a6-4c0f-a2ea-48eccbbffbe6)

---

### 🧱 Step 9.6 – Verify Selected Steps

The selected steps (Trivy and Gitleaks) will now appear under **Displaying Selected Steps**.  
This confirms they’re part of your Build Job configuration.

Click **Save** again to finalize these selections.

![step9-6](https://github.com/user-attachments/assets/17c07513-b8f7-4bcb-8eda-5ab8f702ebf1)

---

### 🧩 Step 9.7 – View Newly Added Steps

Return to the **Job Template Canvas**.  
You’ll now see both steps — *Trivy Image Scanning* and *Gitleaks Creds Scanning* — listed under your **Build Job** section.

> These steps are added sequentially after standard actions like `build_image` and `push_image`.

![step9-7](https://github.com/user-attachments/assets/24561f9e-a1d9-4204-901d-bd943fe7d840)

---

### 🔄 Step 9.8 – Rearrange Steps (Drag & Drop)

The BuildPiper interface allows you to **drag and drop** job steps.  
You can reorder them based on logical execution flow — for instance, run **Gitleaks** before building the image, or **Trivy** right after pushing.

This flexibility ensures each template aligns with your DevSecOps policies.

![step9-8](https://github.com/user-attachments/assets/202107b0-55e2-4c42-b7a0-1624b6ecff2d)

---

## Step 10: Apply the New Job Template to Environment

Once your Job Template is finalized, the next step is to **assign it to a service environment**.

---

### ⚙️ Step 10.1 – Edit the Service Configuration

Go to **Application → Service Overview**, locate your service (e.g., *DEVOPSASTRA*),  
and click the **three-dot menu (⋮)** in the top-right corner to open **Edit Configuration**.

![alt](https://github.com/user-attachments/assets/2fea3bec-4f16-41ff-a337-067c37f16b72)
.
![step10-1](https://github.com/user-attachments/assets/f128d696-0981-4325-9757-a0f2d1f4b18f)

---

### 🧭 Step 10.2 – Select the New Template

In the **Environment Basic Details** form:
1. Select the environment (e.g., `devopsatra-dev`)
2. Choose the **Push Registry** (`bp-nexus`)
3. Scroll to **Select Job Template**
4. From the dropdown, pick your newly created template (e.g., `rebit-training`)
5. Click **Save & Continue**

This replaces the old job template with your updated one for the selected environment.

![step10-2](https://github.com/user-attachments/assets/f596c109-bc9f-4802-b763-df27faa709b0)

---

# ✅ Final Result

You’ve now successfully:
- Created a custom **Job Template**
- Added advanced security scanning steps (**Trivy** & **Gitleaks**)
- Verified those steps in the **Job Template Canvas**
- Reordered and optimized the execution flow using **drag & drop**
- Applied the new Job Template to an active environment configuration

Your BuildPiper setup is now equipped with **DevSecOps-ready automation** — integrating code and image vulnerability scans directly into the build workflow.

---

# 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Job Template Section | Navigate to the Job Template area under Application |
| 2 | Create New Template | Begin new template creation |
| 3 | Configure Basic Details | Define name, description, and job types |
| 4 | Save & Confirm | Finalize the creation process |
| 5 | Manage Templates | Edit or delete existing templates |
| 6 | Edit in Canvas | Open the visual editor |
| 7 | Rearrange Steps | Reorder existing build/deploy actions |
| 8 | Add Custom Step | Extend the template workflow |
| 9 | Add Security Scanning Steps | Insert and configure **Trivy** & **Gitleaks** |
| 10 | Apply Template to Environment | Assign the updated template to an environment for execution |

---

# 💡 Tips for Students

- 🧠 **Clone before you create:** Always start from a default or working template to prevent dependency issues.  
- 🔍 **Security-first mindset:** Integrate vulnerability scanners like **Trivy** and **Gitleaks** early in your build jobs — it’s much easier to catch issues before deployment.  
- 🧱 **Keep logical order:** Ensure job flow follows the sequence — *clone → scan → build → push → deploy*.  
- ⚙️ **Naming discipline:** Use descriptive template names such as `rebit-training-v2` or `ci-secure-pipeline`.  
- 🧩 **Workspace hygiene:** Always confirm workspace paths (e.g., `/bp/workspace`) when configuring scanning steps.  
- 🧭 **Reusability counts:** Job templates can be reused across multiple environments; maintain one golden template per service type.  
- 🔁 **Test after applying:** After linking a new template, run a manual build once to verify the new steps execute properly.  
- 🧾 **YAML mode insight:** Switch to **YAML View** to understand the underlying configuration — useful for version control or troubleshooting.  
- 🚀 **Iterate often:** Keep evolving your template by integrating new scanning or reporting tools as your CI/CD matures.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Job Template Workflow  
