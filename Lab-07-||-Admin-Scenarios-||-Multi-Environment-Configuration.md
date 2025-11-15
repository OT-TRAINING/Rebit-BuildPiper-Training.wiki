## 🎯 Objective
This lab walks you through onboarding & configuring multiple environments under the application and for a single microservice in BuildPiper.

You’ll learn how to:

- In this lab we will be creating QA env for services.
- Attach multiple environments to a single service
- Clone configurations from existing environments
- Customize Git branches for each environment
- Verify independent CI/CD readiness for all environments

By the end of this session, you’ll have one service configured and build-ready across multiple environments.

## Step-by-Step Process

### 🚀 Part 1 : Onboard a New QA Environment
- To create a new environment, click on the “+ ADD ENVIRONMENT” button located at the top right corner of the Environment Overview screen.
- Select the Master env type now as `QA`
- Enter environment name as <yourteamname-qa>
- The name helps identify environments when building or deploying services.
- Select the cluster as rebit-training-k8s-cluster.
- Next, select the Namespace where all deployments for this environment i.e; <yourteamname-qa>.
- Select `bp-nexus`.
- Save the environment configuration.
- This creates your new QA environment and attaches it to the selected cluster, namespace and registry under your team application.


<img width="1463" height="796" alt="image" src="https://github.com/user-attachments/assets/7665ff14-09a5-4997-8552-f59e030e4808" />


### 🚀 Part 2 : Adding Environment to your existing Service
- Here, we will add the QA environment in our existing Backend Service of your teams
- Go to backend service, and click on the service for configuration
- In the top right corner you will get the **Add Environment** option.
- Click on it.
- Configure the following details
- Select the environment from the drop down, which we created in above, i.e; <yourteamname-qa>.
- Select your Push Registry bp-nexus.
- Define Image Name as <yourteamname-backend/qa>.
- Allow manual build/deploy.
- Choose Job Template Version and Job Template <yourteamname-application-v2>.
- Click Save & Continue.

<img width="1463" height="227" alt="Screenshot 2025-11-15 at 8 36 49 PM" src="https://github.com/user-attachments/assets/e9dd9ba1-22ed-4ab1-8736-35271c2bf41a" />


<img width="1463" height="796" alt="image" src="https://github.com/user-attachments/assets/aadc67dc-4cd2-48b1-965c-35342da8674c" />

