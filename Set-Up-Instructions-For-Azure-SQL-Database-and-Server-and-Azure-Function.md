**Step 1:**
In codespaces you will need to install the Azure CLI
Run the following command in the terminal 
`curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash`

**Step 2:**
Go ahead and login to your Azure account by running `az login` in the terminal

**Step 3:**
We will now create a SQL database and server. This part has been automated using ARM template. 
Run the following lines in the terminal

`templateFile="/workspaces/RecruiterBot/DatabaseFunction/IaC/azuredeploy.json"` <br> <br>
`az deployment group create --name *template_name* --resource-group *resource_group_name* --template-file $templateFile --parameters sqlDBName=*chatMessages* administratorLogin=*username* administratorLoginPassword=*password* `

Points to note: <br>
A. Please replace the values marked by * with the actual values corresponding to your Azure account, SQL sever and database name (Remove the *). Also make sure to set an administrator login and password (and remember it!) <br>
B. The templateName can be any name which just marks the template we're using to make and identify the deployment used to make function resource.<br>
C. Please note that the path in templateFile is an absolute path (I tried a relative path but it wasn't working). While it won't matter if you run it on Codespaces, you will have to change it if you run it locally.<br>

If your commands have been executed successfully, you should see this message in your terminal:
![image](https://github.com/radlakha/recruiterbot/assets/80118039/0f8e82b6-991c-4f73-8577-06b74597c484)

<br>**Step 4:**
Here are some steps you will have to take on your portal once you've created the SQL server.
<br> 4.1 Click on the SQL Server and go to the Networking section under Security <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/f0a5c4e3-0719-4869-98cb-f2d907917cdf)

<br> 4.2 Add you IP address here in the firewall settings and save it. 
![image](https://github.com/radlakha/recruiterbot/assets/80118039/92ab3c97-a486-4f50-9162-5433be8058e8)

<br>**Step 5:** 
To make your life easier, go ahead and set up Azure Active Directory admin. You will find it in the Settings section.<br> <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/a971da2a-abb9-49fc-9666-5f61159b3f97)

Click on Set Admin and add yourself and save. 
![image](https://github.com/radlakha/recruiterbot/assets/80118039/6145d077-81c5-4646-9ea9-3d2b0999dbc5)

Go to the Identity tab under Security <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/058e3fe6-1fd2-4fac-b299-b8b181a07f1a)

Make sure system assigned identity is on <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/976a6df2-ee84-483e-a941-d5e456d12e6f)

Note: This is an optional step but it makes authentication much easier. 

<br>**Step 6:**

To ensure everything is set up correctly, you can now navigate to the database associated with the server and login using either of the two methods. Do this by navigating to the query editor section. <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/1733bfbb-e4bb-483d-add0-59e76afb60a3)

The username and password for the SQL server authentication are the ones we created in Step 3 using the ARM template. <br>
If the login is successful, you will now be able to access the query editor and run queries on the database. 

<br>**Step 7:**

We will now create an Azure function which will help us make an API through which we can query our SQL database. This part has been automated using ARM template. 
Run the following lines in the terminal

`templateUri="/workspaces/RecruiterBot/DatabaseFunction/IaC/azurefunctiondeploy.json"` <br> <br>
`az deployment group create --name *templateName* --resource-group *resource_group_name* --template-file $templateUri --parameters appName=*App_Name*`

Points to note: <br>
A. Please replace the values marked by * with the actual values corresponding to your Azure account(Remove the *).<br>
B. The templateName can be any name which just marks the template we're using to make and identify the deployment used to make function resource.<br>
C. Please note that the path in templateUri is an absolute path (I tried a relative path but it wasn't working). While it won't matter if you run it on Codespaces, you will have to change it if you run it locally.<br>

If your commands have been executed successfully, you should see this message in your terminal:
![image](https://github.com/radlakha/recruiterbot/assets/80118039/4e11e8ff-82ba-4af9-a67a-9049a1443aca)

This template will create a Function App, a storage account (necessary to create a function app) and a dynamic App Service Plan. 

**Step 8**
We now need to connect the Function App with the SQL database.<br> 
Head over to the SQL database. Click on Connection Strings under the Settings sections and copy the ADO.NET (Active Directory passwordless authentication) string (the string in the first box in the image below).<br> 
Note that we set this up in Step 5. If we had not done so, we would need to use the SQL Authentication string which would need to have the username and password embedded in it. 

![image](https://github.com/radlakha/recruiterbot/assets/80118039/3aa55cf6-0301-43cf-ad89-a9cef49c8e48)

**Step 9**
Now head over to the function you've created. Under the Settings tab, click on configuration. <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/6099deb9-d206-415d-aaef-b3c112aebc7e)

<br> Click on New Application Setting<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/a8485991-cc51-415b-9dac-9c4ce1f86950)

In the window that opens, add an SqlConnectionString
![image](https://github.com/radlakha/recruiterbot/assets/80118039/c4edf10f-d366-4b8e-b9f0-ade493ddbf13)
Paste the string obtained in step 8 in the value box. Save the settings.<br>

**Step 10**

You will also need to enable system assigned identity in the function. To do so, go under identity, turn the status to on and save.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/93b69e59-2453-436b-bed0-71fc003df94b) <br>

**Step 11**

We will now need to run some queries on our database. Head over to the SQL database created in the portal and click on the Query Editor.
![image](https://github.com/radlakha/recruiterbot/assets/80118039/b5c9dac1-e650-4972-859e-fc999776315c). Run SetUpQuery, CreateTable and InsertExample in order in the editor.<br> 
At the end of it, we will have a table which looks like this <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/d7fdf245-d8bf-4b2a-b6ae-bba4516b9e95)

 
**Step 12**

We will now add code to the Function App we have created on Azure. For that you should have the Azure extension installed in your VSCode. If you're using code spaces on this repository, it will be installed already.<br>
Here's what it should look like.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/dcdc6741-c858-46a9-8bcc-9b76e518a871)

Sign into your Azure account in the Resources Section. If you expand the workplace section, it should look something like this.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/8a3527a1-9651-4aeb-bdad-c07b1709667b)
