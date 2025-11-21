## 🎯 Objective

To provide an overview of V3 Job Template in BuildPiper and explain how to configure and use V3 steps effectively.

# Step-by-Step Process

### Step 1: Creating V3 template:

* By default on Build we got V2 and V3 job template in each application.
* Go to your Application --> Job Template 
* Edit the V3 job template.

<img width="1191" height="538" alt="image" src="https://github.com/user-attachments/assets/f5c79d85-ee87-45f3-b11a-b835bdf2ff15" />

---

### Step 2: Delete all unnecessary stages from the job template so that only the required options appear at your microservice level.

<img width="1363" height="587" alt="image" src="https://github.com/user-attachments/assets/390257fe-7fe6-4611-859d-33765c6c5851" />

### Resultnat Job template:

<img width="554" height="571" alt="image" src="https://github.com/user-attachments/assets/4c7bf555-420d-4df8-8bb2-3962a385766a" />

### Step 3: Click on Build job and delete the below steps
* VM cmd execute
* build_image
* push_image

### Add the below steps

* Gitleaks Creds Scanning
* Maven_Step_V3
Steps in Build job section.

<img width="1366" height="573" alt="image" src="https://github.com/user-attachments/assets/6367b8ae-578d-4db2-b7ae-8906ddddfff7" />

<img width="1366" height="595" alt="image" src="https://github.com/user-attachments/assets/9ec73d1d-5770-4c5a-a5b5-ec82bfd2e8dd" />

---

### Step 4: Go to Deploy Job section and remove **k8 deploy** step 
<img width="1090" height="480" alt="image" src="https://github.com/user-attachments/assets/ed491548-11d1-4f7a-b4de-f5a0f09dc8b5" />

---

### Step 5: Add **Secure_Copy_V3** and **Remote_Process_V3** step with the required details as shown in below image.

* Leave all the placeolder empty that will pass at te run time.

<img width="1366" height="583" alt="image" src="https://github.com/user-attachments/assets/c9ddfcc3-48c3-4cb5-87d5-349ba4ff9d3f" />

---

<img width="1366" height="559" alt="image" src="https://github.com/user-attachments/assets/5a48678f-7bb5-4833-b789-16f563584cfa" />

---

<img width="1366" height="579" alt="image" src="https://github.com/user-attachments/assets/efcb1a61-ba0d-48a4-815b-02507e8cd067" />

---

### Step 6: Create a service with name <team-name>-backend-vm.

<img width="1365" height="570" alt="image" src="https://github.com/user-attachments/assets/47a9a1bd-41df-4fe0-97a1-ae8f7db45634" />

 ### Step 7: Add the env and selecte v3 job template option.
<img width="1365" height="586" alt="image" src="https://github.com/user-attachments/assets/37cb225d-55fa-4a72-b227-fb07eb99ba14" />

---

 ### Step 8: Configure the build details:
 
<img width="1366" height="561" alt="image" src="https://github.com/user-attachments/assets/1b240838-3c4b-41ad-93cc-a679cafb2a1c" />

<img width="1366" height="587" alt="image" src="https://github.com/user-attachments/assets/10dff254-7219-4891-bf0a-d78b54fe7655" />

<img width="1366" height="582" alt="image" src="https://github.com/user-attachments/assets/3854b080-1398-441c-98b4-5e9f295cc801" />

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/36a6d69a-a58d-4cc7-b060-b4c6fb1aab89" />

<img width="1366" height="590" alt="image" src="https://github.com/user-attachments/assets/d27c8dc7-784c-46d4-8138-79aa8d0fe8c2" />

---

 ### Step 9: Configure the Deploy details:
<img width="1366" height="590" alt="image" src="https://github.com/user-attachments/assets/d50b75fa-b171-4838-b8a7-c37c51e31649" />

---
### Step 10:
Fill the require details as shown in below image:

<img width="1365" height="550" alt="image" src="https://github.com/user-attachments/assets/d3307573-e1b6-434f-880f-767865eef046" />

<img width="1366" height="587" alt="image" src="https://github.com/user-attachments/assets/39d5c304-954b-4914-a833-17f5d9b408da" />

<img width="1366" height="582" alt="image" src="https://github.com/user-attachments/assets/878b20ce-bba9-47c9-af9b-a648a1c92102" />

Fill **Remote_Process_V3** stage details as shown below:
<img width="1366" height="577" alt="image" src="https://github.com/user-attachments/assets/3b0339a9-c3dd-4718-a556-36f739bc43a6" />
<img width="1366" height="569" alt="image" src="https://github.com/user-attachments/assets/cda038bc-19cb-4e96-9f82-ff9c9ecebb64" />
<img width="1366" height="605" alt="image" src="https://github.com/user-attachments/assets/65b7c7e1-7d78-4aee-aa74-8b90314860a1" />

* Submit the details.
<img width="1366" height="594" alt="image" src="https://github.com/user-attachments/assets/0448cf7f-21d9-49b6-bde1-2f50d5e2b563" />

---

### Step 11: Trigger the build which will create the artifact on the VM.
<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/71792ab3-4301-463b-8329-f050d338f33a" />

<img width="1366" height="576" alt="image" src="https://github.com/user-attachments/assets/6a185d9c-0fec-417f-88c0-564ca0c0b04b" />

---

### Step 12: Trigger **Deploy**

<img width="2940" height="1606" alt="image" src="https://github.com/user-attachments/assets/a0eefb41-f208-41d7-8910-5cd7583d378a" />
<img width="719" height="393" alt="image" src="https://github.com/user-attachments/assets/016eb6c9-58c6-44ef-9520-732b6bf244a8" />


