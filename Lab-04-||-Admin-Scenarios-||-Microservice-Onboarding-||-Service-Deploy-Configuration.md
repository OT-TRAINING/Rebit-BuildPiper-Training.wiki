## 🎯 Objective
This lab demonstrates how to configure MicroService **Deploy Details (CD)** on Buildpiper for the onboarded service.

## 🚀 Part 2: Deployment Configuration (CD)

### Step 1: Access Deployment Tab

- After a successful build, switch to the **ENV DEPLOY DETAILS** tab, and under that **Deploy Details**. 
- In this we gonna configure how your service will be deployed within the K8s Environment.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/4b6ce308-ee96-4d77-a9c8-8066775e4c84" />


### Step 2: Configure Deployment Details

- Select the Buildpiper UI option configuring your deployment details.

<img width="1463" height="752" alt="Screenshot 2025-11-15 at 3 34 58 PM" src="https://github.com/user-attachments/assets/a9d8b0c4-5a45-4257-b928-e19af480a4af" />


Fill in the following:
- **Service Name**, this will get auto-pouplated.
- **Deployment Name**, this will get auto-pouplated.
- Select **Image Pull Policy** – choose between *Always*.
- **Replicas Count** – defines how many instance of your service to run, keep it as default to `1`.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/18d94788-770c-4309-9f9f-199b06b8deb5" />

- Now, click on **Add Acces Level**
- Select the type as `Is it Private`.
- Fill the placeholders :
   - Name : http
   - Port : 8080
   - TargetPort : 8080
- Click on Add.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/459b391e-0d2f-43d5-8721-1fbc9b6562c9" />

- Click **Continue** once filled.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/b5600b4e-f3ca-47ba-8863-3db33f2a2e62" />


### Step 3: Configure Resource Quotas

- Define CPU and Memory requests and limits for your pods:
- **Request** = minimum resources allocated  
- **Limit** = maximum allowed resources  
- Keep it as default, requests with 100 and max with 500.

This ensures balanced resource utilization and avoids cluster strain.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/8a514b73-ab76-4a17-9280-3e4da10d3813" />

### Step 4: Move to Final Submission

- For now, in our training we don't any other tab scenarios to be filled out, but ask your trainers about the requirement and importance of those.
- At last, click on **Submit** icon and the deployment details are saved successfully.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/050a9550-b73b-4412-b81c-e6d4c8e8b93a" />

---

### Step 4: Trigger Deployment
After successful configuration, click the **Deploy Icon** to start your deployment pipeline. 
 
BuildPiper Deploy Job will perform below actions :
1. Pull the image from your registry  
2. Apply Kubernetes manifests  
3. Validate deployment success
4. And Mark deployment successfull.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/c206259a-734d-4bd5-af57-cc6ed6a4cab2" />

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/0f3c45af-a4ba-45be-8535-5f240d692db2" />

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/d62bd3d1-c95b-4b77-9e53-4b413cf583b7" />


---

## ✅ Final Result

By the end of this lab, you will:
- Have a fully configured **CD Deployment** setup for a microservice and delpoyed service under infrastructure
- Understand how to define resource limits and other important parameters  
- Be able deploy, and monitor your service from the BuildPiper UI.

🎯 **Outcome:** Your service is now live, containerized, and running in a Kubernetes environment via BuildPiper.

---

## 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1–3 | Deploy Configuration | Configure deployment, access, resources |
| 4 | Deployment Trigger | Deploy service and verify status |

---

## 💡 Tips for Students

- Keep **CPU/Memory limits** reasonable to prevent scheduling failures.  
- Use **labels** consistently for better resource management and monitoring.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Deploy Workflow  


