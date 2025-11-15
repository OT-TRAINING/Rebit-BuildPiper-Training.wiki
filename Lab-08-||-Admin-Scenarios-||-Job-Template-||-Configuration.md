## 🎯 Objective

This lab is designed to help beginners understand how to create, configure, and apply **Job Templates** in BuildPiper.  
A Job Template defines the sequence of actions—such as build, scan, push, deploy, promote, and rollback—that power your CI/CD pipeline.

By the end of this lab, you will be able to:

- Create a new **Job Template** from scratch or by cloning an existing one  
- Explore predefined job stages and understand how they fit into the CI/CD workflow  
- Visually manage and reorder job steps using the **Job Template Canvas**  
- Add additional DevSecOps steps like **Trivy** and **Gitleaks**  
- Edit, delete, or reorder stages and steps to match your application needs  
- Assign the completed Job Template to a service environment  
- Validate your configuration by running a build using the updated template

This hands-on exercise ensures that even a 12th-standard student or a fresher can confidently navigate BuildPiper’s job template system and build secure, reusable CI/CD workflows.

---

# Step-by-Step Process

---

### Step 1: Navigate to the Job Templates Section

1. In the left sidebar, click **Application**.
2. Under the Application menu, select **Job Templates**.

This will open the **Job Template Dashboard**, where all job templates for your application are listed.

In this section, you can:

- **View existing job templates** (for example: `DEVOPSASTRA-APPLICATION-V2`).
- **See the list of jobs** included in each template (such as `Build Job`, `deploy_Job`, etc.).
- **Check who last modified the template** and when.
- **Identify which template is currently set as the default** for the application.
  

![step1](https://github.com/user-attachments/assets/bc0f49bf-0a7c-466c-b6a4-43913d10cca3)

---

### Step 2: Create a New Job Template

To create a new Job Template, click the **+ CREATE NEW** button located at the top-right corner of the Job Template Dashboard.

This will open a form where you can start configuring your new template from scratch.

![step2](https://github.com/user-attachments/assets/63a84f17-d6f5-4778-95a6-7d0c1a145676)

---

### Step 3: Configure the Template Basic Details

After clicking **Create New**, a setup window will appear. Here, you will provide the basic information for your new Job Template.

#### 1. Choose a Template to Clone
Use the toggle button at the top to decide whether you want to **clone an existing default template**.  
Cloning is recommended for beginners because it gives you a predefined structure to start with.

#### 2. Enter the Template Name
Type a name for your job template.  
**Example:** `devopsastra-application-extensive-ci`

#### 3. Enter the Template Description
Provide a short description explaining the purpose of the template.  
**Example:** `This Job Template is designed for training purpose.`

#### 4. View the Supported Job Types
BuildPiper supports the following job types, which you can configure later inside the template:

- Build Job  
- Deploy Job  
- Promote Job  
- Rollback Job  
- API Call Job  
- Jira Ticket Job  
- Deploy ConfigMaps Job  
- Deploy Secrets Job  

Once you have entered all the details, click **Save** to create your new Job Template.

![step3](https://github.com/user-attachments/assets/965248e2-2459-47f5-b677-968310489c14)

---

### Step 4: Verify Your Newly Created Job Template

Once you click **Save**, BuildPiper will show a success message confirming that your Job Template has been created.

Your new template (for example: `devopsastra-Application-Extensive-CI`) will now appear in the Job Template list.

From here, you can:

- **View** your template
- **Edit** the template
- **Delete** the template  
  (use the three-dots menu on the right side)

This confirms that your Job Template has been added successfully.

![step4](https://github.com/user-attachments/assets/0c657c48-e03f-43a6-ab00-c5357fb0fd1a)

---

### Step 5: Manage Existing Job Templates

Each Job Template card shows important details such as:

- **Template Name**
- **List of Jobs** included in the template (e.g., Build Job, deploy_Job, etc.)
- **Last Activity** information, including who edited the template

To manage a template:

1. Click the **three-dot menu (⋮)** on the top-right corner of the template card.
2. Select:
   - **Edit** – to update or modify the template.
   - **Delete** – to remove the template permanently.

This allows you to keep your templates clean, updated, and aligned with your CI/CD needs.

![step5](https://github.com/user-attachments/assets/c2a4a70b-4922-4c97-badc-27f74ce833a3)

---

### Step 6: Edit the Job Template

After clicking **Edit**, BuildPiper opens the **Job Template Canvas** — a visual editor where you can manage all stages and steps of your template.

On this screen, you can:

- **View all stages** of the Job Template  
  (e.g., Build Job, Deploy Job, Promote Job, Rollback Job, etc.)

- **View the steps inside each stage**  
  (e.g., clone_repo, pre hook, build_image, push_image, post hook)

- **Add, remove, or reorder steps** using a simple visual interface

This canvas helps you understand the complete workflow of your CI/CD process in a clear and structured way.

![step6](https://github.com/user-attachments/assets/d363591e-b717-4205-ad8a-53033a6f8f93)

---

## Step 7: Explore and Rearrange Steps

Every job stage—such as **Build Job** or **Deploy Job**—includes a predefined collection of steps.  
From the Job Template Canvas, you can easily:

- **Drag and drop** steps to adjust the execution order  
- **Add new steps** to extend your workflow  
- **Remove steps** that are not relevant to your service  
- Inspect common steps such as:
  - `clone_repo`
  - `pre_hook`
  - `build_image`
  - `push_image`
  - `image_cleanup`
  - `post_hook`

> 💡 **Tip:**  
> The order of these steps directly impacts how your pipeline behaves.  
> Always keep dependent steps in the correct sequence (e.g., cloning must occur before building).

---

### Step 8: Add New Steps (Optional)

At the bottom of each job stage, you will see a **+ Add New Step** button.  
Click this button whenever you want to extend the workflow by adding additional actions.

You can use this option to:

- Add a **custom validation** step  
- Integrate **third-party tools**  
- Insert additional commands needed for your build or deployment  
- Enhance or customize the overall CI/CD workflow  

BuildPiper allows you to visually add and organize steps, making it easy even for beginners to modify the job pipeline.  

![step8](https://github.com/user-attachments/assets/5d45b26c-e57c-463c-8e94-e15db93bba1c)

---

## Step 9: Add Extensive CI Steps

After adding new steps in the previous section, we’ll now include additional **security scans** in the Build Job — such as **Trivy** for image scanning and **Gitleaks** for credentials scanning.

---

### Step 9.1: Search for a Step

After clicking **Add New Step**, a new window will appear where you can search for the step you want to add.

1. Go to the search bar on the right.
2. Type the name of the step you want to add.  
   **Example:** `trivy`
3. Press **Enter** to view the matching results.

> **Tip:**  
> You can also filter steps by category using the **Add Steps By Category** dropdown for quicker navigation.

![step9-1](https://github.com/user-attachments/assets/6bb58f29-a3ea-42ae-a0b8-5db97bb589a7)

---

### Step 9.2: Select the Step

After the search results appear, look for the step you want to add — in this example, **Trivy Image Scanning Step**.

1. Hover over the step card.
2. Click the **+ Select Step** button to choose it.

Once selected, the configuration form for this step will open on the right side of the screen, allowing you to set up its parameters.

![step9-2](https://github.com/user-attachments/assets/fd5f463c-6fdb-442f-ab67-da670f0790db)

---

### Step 9.3: Configure Step Parameters

After selecting the step, a configuration panel will appear on the right side of the screen.  
Here, you must fill in the required parameters based on your organization's security or scanning policies.

Use the following example values as a reference:

| Field                       | Example / Recommendation                                  |
|-----------------------------|------------------------------------------------------------|
| **VALIDATION_FAILURE_ACTION** | `WARNING`                                                |
| **SLEEP_DURATION**            | `0s`                                                     |
| **SCANNER**                   | `IMAGE`                                                  |
| **SCAN_SEVERITY**            | `HIGH,CRITICAL`                                          |
| **FORMAT_ARG**               | `--format template --template @/contrib/html.tpl`        |
| **OUTPUT_ARG**               | `-o trivy-report.html`                                   |
| **WORKSPACE** *(required)*   | `/bp/workspace`                                          |

Once all fields are filled:

➡️ Click **Save** to add the step to your Job Template.

![step9-3](https://github.com/user-attachments/assets/c6b0008e-03c6-4e47-9dad-7bd77f99feca)

---

### Step 9.4: Add Another Step (Example: Gitleaks)

You can add multiple steps to the same job.  
To add the **Gitleaks Creds Scanning Step**, follow these steps:

1. Use the search bar and type **gitleaks**.
2. The matching steps will appear below the search bar.
3. Hover over the desired step to reveal the **+ Select Step** button.
4. Click **+ Select Step** to add it to your job.

Your previously selected step will also be visible at the top under **Displaying Selected Steps**.

![step9-4](https://github.com/user-attachments/assets/01ae8869-dc31-4b2b-90c4-b1718dc6ea55)

---

### Step 9.5: Configure the Gitleaks Step

After selecting the **Gitleaks Creds Scanning Step**, a configuration panel will appear on the right.  
Fill in the required fields based on your organization’s security requirements.

Use the following example values as a reference:

| Field                       | Example Value     |
|-----------------------------|-------------------|
| **VALIDATION_FAILURE_ACTION** | `WARNING`        |
| **SLEEP_DURATION**            | `0s`             |
| **FORMAT_ARG**               | `json`           |
| **OUTPUT_ARG**               | `gitleaks.json`  |
| **WORKSPACE** *(required)*   | `/bp/workspace`  |

Once all fields are filled:

➡️ Click **Save** to finalize and add the Gitleaks step to your job.

![step9-5](https://github.com/user-attachments/assets/a98b53f3-d1a6-4c0f-a2ea-48eccbbffbe6)

---

### Step 9.6: Verify the Selected Steps

Once you choose your steps, they will appear at the top under **Displaying Selected Steps**.  
Here, you should now see:

- **Trivy Image Scanning Step**
- **Gitleaks Creds Scanning Step**

This confirms that both steps have been successfully added to your Build Job.

After verifying the selected items:

➡️ Click **Save** to finalize and apply these steps to your job template.

![step9-6](https://github.com/user-attachments/assets/17c07513-b8f7-4bcb-8eda-5ab8f702ebf1)

---

### Step 9.7: View Your Newly Added Steps

After saving the steps, you will be redirected back to the **Job Template Canvas**.

Under the **Build Job** section, you should now see the newly added steps:

- **Trivy Image Scanning Step**
- **Gitleaks Creds Scanning Step**

These steps appear in sequence after the existing build-related steps (such as `build_image`, `push_image`, and `post_hook`).

This confirms that your security scanning steps have been successfully added to the workflow.

![step9-7](https://github.com/user-attachments/assets/36aafa8a-1da9-4ca9-b4c5-d4fcf0f0e411)

---

### Step 9.8: Rearrange Steps (Drag & Drop)

BuildPiper allows you to easily **reorder steps** within a job using a simple **drag-and-drop** interface.

You can move steps up or down to match the correct execution sequence. For example:

- Run **Gitleaks Creds Scan** before running any build actions.
- Place **Trivy Image Scanning** after the image is built or pushed.

This flexibility helps you design workflows that follow your organization’s DevSecOps standards.

Just click, drag, and drop the step to your preferred position.

![step9-8](https://github.com/user-attachments/assets/e1338164-c5e7-444f-a76a-83d197e97dfc)

---

## Step 10: Apply the New Job Template to an Environment

After finalizing your Job Template, the next step is to **assign it to a service environment**.  
This ensures your application uses the updated build and deployment workflow during CI/CD execution.

You will now navigate to your service configuration and update the environment settings to use the newly created Job Template.

---

### Step 10.1: Edit the Service Configuration

Navigate to **Application → Service Overview** and locate the service where you want to apply the new Job Template.

For example: **DEVOPSASTRA-BACKEND-APP**

1. Click on the service name to open its details.
2. In the top-right corner of the environment panel, click the **three-dot menu (⋮)**.
3. Select **Edit** to modify the environment’s build/deploy configuration.

This will open the environment settings where you can assign your newly created Job Template.

![alt](https://github.com/user-attachments/assets/2fea3bec-4f16-41ff-a337-067c37f16b72)
.
![step10-1](https://github.com/user-attachments/assets/f128d696-0981-4325-9757-a0f2d1f4b18f)

---

### Step 10.2: Select the New Job Template

Inside the **Environment Basic Details** window:

1. **Select Environment** – Choose the environment where this template should be applied  
   *(Example: `devopsastra-dev`)*

2. **Select Push Registry** – Choose your image registry  
   *(Example: `bp-nexus`)*

3. Scroll down to **Select Job Template**

4. Open the dropdown list and choose your newly created Job Template  
   *(Example: `REBIT-TRAINING`)*

5. Click **Save & Continue** to apply the change.

Your service environment will now start using the updated Job Template for all future builds and deployments.

![step10-2](https://github.com/user-attachments/assets/99fa82ef-acdf-42b3-b99c-e1ef8604b565)

---

# ✅ Final Result

You have now successfully completed the end-to-end configuration of a secure and customized Job Template in BuildPiper. This workflow has enabled you to:

- Create and configure a custom **Job Template**
- Add advanced security scanning steps, including:
  - **Trivy Image Scanning**
  - **Gitleaks Credentials Scanning**
- Validate and visualize all steps in the **Job Template Canvas**
- Optimize execution flow through **drag-and-drop reordering**
- Apply your newly created Job Template to a live **service environment**

With this setup, your BuildPiper pipeline is now enhanced with **DevSecOps-ready automation**, seamlessly integrating source-code and image vulnerability scanning into the build lifecycle.  
This ensures stronger security posture, reduced risk exposure, and improved compliance — all without manual intervention.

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

- 🧠 **Clone before you create:**  
  Start by cloning a default or proven template. This minimizes dependency gaps and ensures you have a functional baseline.

- 🔍 **Adopt a security-first mindset:**  
  Integrate scanning tools like **Trivy** and **Gitleaks** early in the build cycle. Catching vulnerabilities pre-deployment saves time and reduces risk.

- 🧱 **Maintain a logical job flow:**  
  A recommended sequence is:  
  **clone → scan → build → push → deploy**

- ⚙️ **Use clear and consistent naming:**  
  Choose meaningful names such as `rebit-training-v2` or `ci-secure-pipeline` so templates are easy to identify later.

- 🧩 **Validate workspace paths:**  
  Always double-check workspace configurations (e.g., `/bp/workspace`) when setting up scanning steps. Incorrect paths lead to failed executions.

- 🧭 **Prioritize reusability:**  
  One well-structured Job Template can support multiple environments. Maintain a “golden template” for each type of service.

- 🔁 **Test after applying changes:**  
  Once you link a modified template to an environment, run a manual build to ensure the new steps execute as expected.

- 🧾 **Leverage YAML Mode for insight:**  
  Switch to **YAML View** to understand the underlying configuration. This is extremely helpful for troubleshooting or version control.

- 🚀 **Iterate continuously:**  
  As your CI/CD maturity grows, enhance your pipeline by adding new scanning, reporting, or validation tools.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Job Template Workflow  
