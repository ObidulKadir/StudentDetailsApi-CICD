# Student Details API Testing using Jenkins and Newman (CI/CD)

This project demonstrates how to run Postman API test collections using **Newman** and integrate them with **Jenkins** for Continuous Integration and Continuous Testing.

---

# Project Structure

```
📦 StudentDetailsApi-CICD
├─ StudentDetailsApi.postman_collection.json
├─ StudentDetailsEnvironment.postman_environment.json
├─ JenkinsJobUsingGitHub.mp4
└─ README.md
```
---

# Prerequisites

Make sure the following tools are installed:

- Jenkins
- Node.js
- Newman
- Git

---

# Install Newman

Install Newman globally using npm:

```bash
npm install -g newman
```

# Option 1: Run Collection from Local Machine using Jenkins
## Step 1: Create Jenkins Job

1. Open Jenkins Dashboard
2. Click New Item
3. Enter Job Name
4. Select Freestyle Project
5. Click OK


## Step 2: Configure Build Step


1. Go to **Build Steps**
2. Click **Add build step**
3. Select **Execute Windows batch command**

``` 
Add command:
cd D:\PersonalSpace\PracticeSpace\PostMan\New folder
newman run "Booking API Test Suite.postman_collection.json" -e "Booking API Test Suite.postman_environment.json"

cd locationofyourProject
newman command to run
```
# Option 2: Run Collection from GitHub (Recommended)

This is the recommended approach for CI/CD.


## Step 1: Create Jenkins Job

1. Go to **Jenkins Dashboard**
2. Click **New Item**
3. Enter **Job Name**
4. Select **Freestyle Project**
5. Click **OK**


## Step 2: Configure GitHub Repository

1. Go to **Source Code Management**
2. Select **Git**
3. Enter **Repository URL**

``` bash
https://github.com/ObidulKadir/StudentDetailsApi-CICD.git

```

4. In Branches to build, enter:
```
*/main
```
## Step 3: Configure Build Trigger (Optional)

1. Enable automatic build when changes are pushed.  
2. Go to **Build Triggers**.  
3. Select **Poll SCM**.  
4. Enter the schedule: * * * *
Note: This will check for changes every minute.

---

## Step 4: Configure Build Step

1. Go to **Build Steps**.  
2. Click **Add build step**.  
3. Select **Execute Windows batch command**.  
4. Enter the following command to run your Postman collection:

```bat
newman run StudentDetailsApi.postman_collection.json -e StudentDetailsEnvironment.postman_environment.json
```

## Step 4: Apply & Save
## Step 5: Click on the Build Now
