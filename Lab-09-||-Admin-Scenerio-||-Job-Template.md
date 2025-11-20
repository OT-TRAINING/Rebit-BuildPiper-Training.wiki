## 🎯 Objective

This document outlines the current Rebit build scenario, where the Java application is compiled outside the Dockerfile using our multi-version Maven build step. After the build completes, only the generated JAR file is copied into the final image through the Dockerfile. This approach helps maintain cleaner images, optimizes build time, and ensures consistent Java artifact generation across environments.

---

# Step-by-Step Process

### Step 1: Manage Existing Job Templates

1. Click the **three-dot menu (⋮)** on the top-right corner of the template card.
2. Select:
   - **Edit** – to update or modify the template.
<img width="1366" height="571" alt="image" src="https://github.com/user-attachments/assets/2730a75b-4bb5-4038-9836-db4dc016b664" />

---

### Step 2: Edit the Job Template

After clicking **Edit**, BuildPiper opens the **Job Template Canvas** — a visual editor where you can manage all stages and steps of your template.

This canvas helps you understand the complete workflow of your CI/CD process in a clear and structured way.
<img width="1357" height="566" alt="image" src="https://github.com/user-attachments/assets/704091b4-203d-4022-8f46-b73cc320b02d" />

---

## Step 3: Add Maven Steps

Search for Maven_Step and Clcik on Maven_Step and fill the required details:
<img width="1366" height="582" alt="image" src="https://github.com/user-attachments/assets/b4d94bb0-d8a6-443c-b40a-fb7dfd31b8c2" />

---

* **INSTRUCTION** - Mvn command to build the code
* **JAVA_VERSION** – Specify the Java version required to compile the project.
* **MAVEN_VERSION** – Provide the Maven version compatible with the selected Java version.
<img width="1364" height="567" alt="image" src="https://github.com/user-attachments/assets/60710412-f3e5-4340-8cc7-1e3f6382e065" />

---

## Step 4: Save theJob template and rearrange the Maven step.

<img width="1366" height="578" alt="image" src="https://github.com/user-attachments/assets/35358ab9-a185-4fe5-bb16-cb551b51aa34" />

## Step 5: Attach the Job template in Service and Trigger the buiild. 

<img width="1366" height="567" alt="image" src="https://github.com/user-attachments/assets/2a2025f0-cd4c-4d44-b4c5-1d37d8bc1a1b" />


# ✅ Final Result

You have now successfully completed the end-to-end configuration of a secure and customized Job Template in BuildPiper. 

Now Run Build Job to validate - New Steps running .

<img width="1363" height="575" alt="image" src="https://github.com/user-attachments/assets/ad5f4181-c248-46f0-bc4b-95004b24cd07" />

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
| 9 | Add Security Scanning Steps | Insert and configure **Maven step** |
| 10 | Apply Template to Environment | Assign the updated template to an environment for execution |
| 11 | Final Result | validate new steps will run or not |

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Job Template Workflow  
