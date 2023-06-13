**Step 1:**
In codespaces you will need to install the Azure CLI
Run the following command in the terminal 
`curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash`

**Step 2:**
Go ahead and login to your Azure account by running `az login` in the terminal

**Step 3:**
We will now create a SQL database and server. This part has been automated using ARM template. 
Run the following lines in the terminal

`templateFile="/workspaces/RecruiterBot/ARMTemplates/azureSQLdeploy.json"` <br> <br>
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

Run the query to create a table in the query editor. Validate by inserting an example into the table. 
At the end of it, we will have a table which looks like this <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/d7fdf245-d8bf-4b2a-b6ae-bba4516b9e95)