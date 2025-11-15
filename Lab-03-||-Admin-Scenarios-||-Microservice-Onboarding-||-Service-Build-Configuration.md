## 🎯 Objective
This lab demonstrates how to configure MicroService **Build deatils (CI)**

---

## 🚀 Part 1: Build Configuration (CI)

### Step 1: Configure Build
- Click on the your backend service, which will land you upon the configuration detail page. 
- Under the **ENV BUILD DETAILS** tab. 
- Click on **Configure Build** to define your build configurations.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/39dc8a7b-f185-4621-9930-01928edd3386" />
---

### Step 2: Add Source Details
Fill in the required fields:
1. Select your **Git Repository URL**, i.e; `rebit-training-repo`.
2. Click **Load Branches**
3. Choose the **Branch Name** `training`.
4. Enter **Build Context** `backend` keeping this scope defines as root scope of the application code under git repository.
5. Enter **Dockerfile Path** i.e; `Dockerfile`
6. Click **Continue** to proceed.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/6a9117e1-68fc-42ca-9a43-7e38198a9add" />

---

### Step 3: Add Build Environment Variables
- You can define any **Build Environment Variables** or choose to skip if not required, in our case we will skip. 
- Once reviewed, click **Continue**.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/4039b599-2ae7-4063-b30e-e3008b60777d" />
---

### Step 4: Configure Build Hooks
- If you have **Pre Hooks** or **Post Hooks**, configure them here, in our case we will skip.
- Otherwise, leave them as **No** and click **Submit** to finalize the build configuration.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/20f713a9-79e8-4c11-a4b4-958e0c0f893f" />

---

### Step 5: Review Build Configuration
- After submission, your newly created service will display a **Stable Configuration** status.  
- Click on the **Details Icon** to open the configuration summary.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/f4218300-8c12-45cb-9501-cee7549dd245" />

---

### Step 6: Trigger Build
Click on the **Build Icon** to start the build process for your microservice, as discussed and learned in User End Scenarios Lab. 
This triggers the CI/Build Operation and initiates the Docker image build process

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/698f3da2-1d13-40c8-a050-da412cb2b513" />
<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/700e74eb-8c72-4c0e-8628-f9cdd6faf634" />


---

## ✅ Final Result

By the end of this lab, you will:
- Have a fully configured **CI Build** and Image artifcat build for your backend microservice.  
- Able to review logs section of Builds

---

## 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1–6 | Build Configuration | Connect repo, define Dockerfile, trigger build |

---

## 💡 Tips for Students

- Always double-check the **Dockerfile path** and **branch name** before triggering builds.  
- Use **pre/post hooks** to automate tasks around builds and deployments. 

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Build Workflow  
