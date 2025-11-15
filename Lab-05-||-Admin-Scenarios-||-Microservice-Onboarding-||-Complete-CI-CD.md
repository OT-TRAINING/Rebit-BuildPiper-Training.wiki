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


### 🚀 Part 3 : Configure Deploy Details of the service.
- Select the Buildpiper UI option configuring your deployment details.
- Service Name, this will get auto-pouplated.
- Deployment Name, this will get auto-pouplated.
- Select Image Pull Policy – choose between Always.
- Replicas Count – defines how many instance of your service to run, keep it as default to 1.
- Now, click on Add Acces Level, `Note: Now the service is frontend, and this has to be publically accessible, the access level would be created in a public manner`
- Select the type as `Is it Public`
- Fill the placeholders :
    - Name : http
    - Select Ingress : `public-ingress`
    - URL : <yourteamname.rebit.com>
    - Expose Path : `/`
    - Port : 3000
    - TargetPort : 3000

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/d5ca2876-738f-40d1-a61e-005ebecbec87" />


<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/7b9af5cc-38a0-453c-b164-6301013f2e2d" />


- Select the resource quota as default for both requests and limits.
- Now, Continue to **Environment variables** Section. As you have to define the endpoint of your backend service to connect to frontend service.
- Select the option of `Define Raw Key Value Pairs` and define
    - `BACKEND_URL` : `http://yourteamname-backend-app-dev-yourteamname-dev:8080`
    **Note : This details you can get in your backend service deployment detail, if any queries ask your instructor`.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/b3abf2e3-8a5c-4873-adef-b080ff7f7644" />


- At last, move to last section and click on **Submit** icon and the deployment details are saved successfully.
- And your deployment configurations are saved successfully.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/55544276-7801-4f32-944f-d0ef2558e70d" />


### 🚀 Part 4 : Let's trigger the service and get UI accessible.
- Click on the **Build Icon** and use option `Trigger Build & Deploy`.

<img width="1463" height="752" alt="Screenshot 2025-11-15 at 5 14 54 PM" src="https://github.com/user-attachments/assets/4a629cda-3b10-43cb-a42a-20c295234340" />

- Check the logs section using Log icon and Deployment in action using Monitoring Analytics option.

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/dcc801bf-4b5c-4d80-af8c-c43c43099d0f" />


<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/f9d8e142-5344-4234-8fe3-bb967042df04" />


- Now to access your application, lets take your URL and map with external domain to access it on browser
- Open your `/etc/hosts` file, in your local system and add below lines.
`
13.127.92.9 <yourteamname>.rebit.com
13.204.96.60 <yourteamname>.rebit.com
`

<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/be1f8105-b1fc-4d76-88e3-5f40d2c7724f" />


<img width="1463" height="752" alt="image" src="https://github.com/user-attachments/assets/58bed1e0-88f3-456d-97ed-2e07c6621c86" />




🎯 **Outcome:** Your frontend service is now live, containerized, and running in a Kubernetes environment via BuildPiper and you can access E2E application.


---

**Author:** BuildPiper Training Team
  
**Lab Type:** Frontend Module

**Module:** Complete CI/CD

    


