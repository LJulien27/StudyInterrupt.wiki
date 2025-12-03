# Environment Setup (for running the project locally, this is no longer needed now that the project is hosted)

## This page will allow you to easily setup your environment to code the python backend of StudyInterrupt

### 1. Download and install Pycharm
Use this link to download Pycharm: https://www.jetbrains.com/pycharm/download/?section=windows 
<br>
The professional version is much better. We can all apply to get a free professional version through their student program

### 2. Download and install docker desktop
Use this link to download docker desktop: https://www.docker.com/products/docker-desktop/

### 3. startup a docker database
use this command in Powershell to startup a local mongoDB database: `docker run -d -p 27017:27017 --name mongodb -d mongo`
<br>

### 4. Open The project
Go into pycharm and select open. then select the "Backend" folder of our project and you should be good to go

### 5. (optional) Run the project.
In Pycharm simply click on the button and the API will start. you can see the API docs at http://localhost:8000/docs . 

# Running tests
### 1. Select the api_test.py file
### 2. Select run with coverage
### 3. You will then see the test results and a coverage report will appear
