Note: Please come to this WikiPage after completing all the steps in the [Set Up Instructions For Azure SQL Database and Server](https://github.com/radlakha/recruiterbot/wiki/Set-Up-Instructions-For-Azure-SQL-Database-and-Server) WikiPage.<br> 
<br>**Step 1:**

We will create an Azure function which will help us make an API through which we can query our SQL database. This part has been automated using ARM template. 
Run the following lines in the terminal

`templateUri="/workspaces/RecruiterBot/ARMTemplates/azurefunctiondeploy.json"` <br> <br>
`az deployment group create --name *templateName* --resource-group *resource_group_name* --template-file $templateUri`

Points to note: <br>
A. Please replace the values marked by * with the actual values corresponding to your Azure account(Remove the *).<br>
B. The templateName can be any name which just marks the template we're using to make and identify the deployment used to make function resource.<br>
C. Please note that the path in templateUri is an absolute path (I tried a relative path but it wasn't working). While it won't matter if you run it on Codespaces, you will have to change it if you run it locally.<br>
D. These commands automatically generate a unique string for your function, server and storage, saving you the trouble of naming them. 

If your commands have been executed successfully, you should see this message in your terminal:
![image](https://github.com/radlakha/recruiterbot/assets/80118039/4e11e8ff-82ba-4af9-a67a-9049a1443aca)

This template will create a Function App, a storage account (necessary to create a function app) and an App Service Plan. 

<br>**Step 2**
We now need to connect the Function App with the SQL database created in the previous Wiki Page.<br> 
Head over to the SQL database. Click on Connection Strings under the Settings sections and copy the ADO.NET (Active Directory passwordless authentication) string (the string in the first box in the image below).<br> 
Note that we set this up in Step 5 in the database Wiki Page. If we had not done so, we would need to use the SQL Authentication string which would need to have the username and password embedded in it. 

![image](https://github.com/radlakha/recruiterbot/assets/80118039/3aa55cf6-0301-43cf-ad89-a9cef49c8e48)

<br>**Step 3**
Now head over to the function you've created. Under the Settings tab, click on configuration. <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/6099deb9-d206-415d-aaef-b3c112aebc7e)

<br> Click on New Application Setting<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/a8485991-cc51-415b-9dac-9c4ce1f86950)

In the window that opens, add an SqlConnectionString
![image](https://github.com/radlakha/recruiterbot/assets/80118039/c4edf10f-d366-4b8e-b9f0-ade493ddbf13)
Paste the string obtained in step 2 in the value box. Save the settings.<br>

<br>**Step 4**

You will also need to enable system assigned identity in the function. To do so, go under identity, turn the status to on and save.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/93b69e59-2453-436b-bed0-71fc003df94b) <br>

<br>**Step 5**

We will now need to run a query on our database to give permissions to our newly created function. Head over to the SQL database created in the portal and click on the Query Editor.
Run SetUpQuery in the editor. Replace the name in brackets with the name of your function.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/b5c9dac1-e650-4972-859e-fc999776315c). 

<br>**Step 6**

We will now add code to the Function App we have created on Azure. For that you should have the Azure extension installed in your VSCode. If you're using code spaces on this repository, it should be already installed.<br>
Here's what it should look like.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/dcdc6741-c858-46a9-8bcc-9b76e518a871)

Sign into your Azure account in the Resources Section. If you expand the workplace section, it should look something like this.<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/b414657f-9c3c-4b1c-bd0c-74c5ab79ebbf)

<br>**Step 7**
Go ahead and click on the deploy icon<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/4c0f3c31-dcc9-442e-a1f8-6ff9a7456bf2)
<br> and deploy to Function App <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/ab838ea8-c4c3-469f-ac32-6d34ca89fb8e)
<br>A small window should pop up above asking you to Select a resource. Select your recently created function. Confirm the deployment. The function should be successfully deployed.

<br>**Test It Out**
<br>You can check it via going to the function in your Azure portal, select 'Functions' under Functions (see SS below)<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/572c07ea-600b-4297-ab22-36f67c747036)
<br>
Your newly created function should be visible like this<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/5b932f24-78c5-433b-8da1-cd2d8821c0f1)<br>

Go to code and test<br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/c71e8e32-b6a1-4c29-b0f2-31c482fbe960)

<br>And then click on Test and Run 
![image](https://github.com/radlakha/recruiterbot/assets/80118039/d7685055-c1a2-4a90-8e8b-1e97f7cb033d)

You can query your database with the JSON body. The keys are the table columns. (The values in 2 of our 4 columns are automatically generated, thus we do not need to include them. <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/f56a2594-6b59-4a00-8827-316f4c16a57c)

<br>Volià! Our insertion query was successful. You can cross check it by fetching the records from your Azure database. <br>
![image](https://github.com/radlakha/recruiterbot/assets/80118039/23fd6cc0-9f4b-42a4-b522-854204a23240)
