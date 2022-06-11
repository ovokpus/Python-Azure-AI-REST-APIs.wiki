# Create an Azure App Services resource

Now that we have our API on GitHub, it is time to create an Azure App Services resource. We have Linux as the App Service OS. Follow the steps below to create the resource.

Step - 1: Search for "App Services" in azure portal. Visit the [Azure Portal](https://portal.azure.com/) to create the app services resource. Search the app services on the Azure Portal, and click on one in the Services section.

![image](https://user-images.githubusercontent.com/64817005/173186768-c819f37c-4363-4c14-a695-c143a07e1523.png)

Step - 2: Fill in the details to create the resource

![image](https://user-images.githubusercontent.com/64817005/173186787-5021af9b-f833-4758-ac5c-8b7bae283f6a.png)

Step - 3: Fill in the details to create the resource

![image](https://user-images.githubusercontent.com/64817005/173186804-55ca0e53-76f4-4fed-9724-7fd72d446298.png)

Step - 4: Resource deployed successfully

![image](https://user-images.githubusercontent.com/64817005/173186823-6c46c102-7c40-4e2a-9ad3-cbe0ff41132d.png)

Step - 5: Access the deployed resource

![image](https://user-images.githubusercontent.com/64817005/173186852-44875f00-2763-4cce-bf4d-23f6b9e5094f.png)

Step - 6: Provide the startup command for starting the web server. Now, as we are going to deploy a FastAPI project on app service, we would need a WSGI server like gunicorn.

Azure App Service for Linux with its Oryx build runner when identifies Python web apps run them using Gunicorn, a WSGI server. So your startup script can have the gunicorn command to spin up the FastAPI app with the help of Gunicorn’s worker class uvicorn.workers.UvicornWorker.

We need to specify the startup command, i.e., the command that needs to be run to start your app. Go to the “Configuration” section from the left navigation bar in the App Services dashboard. Then, go to “General Settings” and type the command shown below:

```bash
gunicorn -w 2 -k uvicorn.workers.UvicornWorker main:app
```
This command tells the gunicorn to use uvicorn server and run the main.py file with 2 workers. The -w indicates the number of workers you want to spin up with Gunicorn.

After that, click on the “Save” button.


![image](https://user-images.githubusercontent.com/64817005/173186873-d37ddefa-870b-4ebe-b475-89325f71c9b3.png)

Step - 7: Connect to GitHub repository

![image](https://user-images.githubusercontent.com/64817005/173186888-e7846c22-d4b1-4dae-aa90-4467e300630b.png)

Step - 8: Connect to GitHub repository. Go to the “Deployment Center” section from the left navigation bar. Then, connect your GitHub account and authorize the App Service to access your GitHub repositories. Then, select all the necessary details as shown in the snapshots above. Now, if anything changes in your GitHub repository, Azure will make sure to integrate and deploy it automatically on App Services. This is the main concept of CI/CD pipelines.

![image](https://user-images.githubusercontent.com/64817005/173186904-b54a412d-8952-4191-853d-bb8673abd244.png)

