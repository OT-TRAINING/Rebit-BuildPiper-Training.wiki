## 🎯 Objective
This lab demonstrates how to onboard a new microservice in BuildPiper.

---

### Step 1: Select Application Menu
- From the left navigation panel, select **Application** to view the list of existing applications.
- Locate your application — `<yourteamname-application>`. 

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/b8945c18-76b0-4177-abb7-0a878669c781" />---

### Step 2: Service Overview 
- Post selecting your application, click on `Service Overview Page`
- And you will land upon the page, where you can start creating your first service.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/9e7226a5-eec9-4813-b2a5-dff052c274db" />

---

### Step 3: Add a New Service
- Click on **+ Add Service** to create a new microservice.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/513d6f0d-7eaf-48db-80a4-139427f22eeb" />
---

### Step 4: Enter Service Details
- Provide a service name as `<yourteamname-backend-app>`.  
- Rest options leave as is default.
- Click **Save & Continue** to proceed.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/c7a5c45a-55e7-4d54-86b0-1d5c4eabc61a" />

---

### Step 5: Configure Environment Details along with Registry Details
- Post configuring service name, it will land on configuring the environment of the service
- Select the environment from the drop down, which we created in our previous lab, i.e; `<yourteamname-dev>`.  
- Select your **Push Registry** `bp-nexus`.
- Define **Image Name** as `<yourteamname-backend/dev>`.
- Allow manual build/deploy.
- Choose **Job Template Version** and **Job Template** `<yourteamname-application-v2>`
- Click **Save & Continue**.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/e6e03355-e92c-4724-b46f-78b88c60c12b" />

---

### Step 7: Verify your Service
- Here you will see newly created service on the service overview landing page

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/d95129d3-e9f2-4e3f-b1e6-476b792e9ddf" />

---

## 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1-5 | Service Configuration | create service, select environment, registry |
| 6 | Verify your work |
---

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Microservice Configuration