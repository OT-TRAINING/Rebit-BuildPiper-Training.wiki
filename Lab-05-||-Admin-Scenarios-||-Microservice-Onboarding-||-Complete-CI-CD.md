## 🎯 Objective
As in our previous lab, we onboarded one backend service, we will be onboarding a frontend service now, giving us a complete UI to access our application end to end.

### 🚀 Part 1 : Onboard a New Service and configure the env.
- Go to **Service Overview** Page.
- Click on `Add Service` on top right corner
- Give your service a name `<yourteamname-frontend-app>`.
- Select the environment `<youteamname-dev>`.
- Select the registry `bp-nexus`.
- Proivde the image name `<yourteamname-frontend/dev>`.
- Select the Job template default.
- Click on **Save and Continue**.

Note : Still any queries refer to [Lab No 2](https://github.com/OT-TRAINING/Rebit-BuildPiper-Training/wiki/Lab-02-%7C%7C-Admin-Scenarios-%7C%7C-Microservice-Onboarding) or ask your instructor.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/73e537f1-42fb-4bdd-b386-53d77ccb98be" />


<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/91d4e5a9-380c-47a1-b382-927922d20998" />


### 🚀 Part 2 : Configure Build Details of the service.
- Click on Configure Build to define your build configurations.
- Select your Git Repository URL, i.e; rebit-training-repo.
- Click Load Branches
- Choose the Branch Name training.
- Enter Build Context `frontend` keeping this scope defines as root scope of the application code under git repository.
- Enter Dockerfile Path i.e; Dockerfile
- Click Continue to proceed.
- Finally, Click **Submit** to finalize the build configuration.

Note : Still any queries refer to [Lab No 3](https://github.com/OT-TRAINING/Rebit-BuildPiper-Training/wiki/Lab-03-%7C%7C-Admin-Scenarios-%7C%7C-Microservice-Onboarding-%7C%7C-Service-Build-Configuration) or ask your instructor.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/c2f48a3f-7157-4384-bc16-45ac57643cb2" />

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/e48cd588-0306-4b0a-aa9d-166d08dcfd0c" />

